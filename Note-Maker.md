<%*
// Obsidian Templater – Notizerstellung
// Erwartet die bestehende data/config-Datei sowie default.json und eine Bereichs-JSON.

await tp.file.include("[[./data/config]]");

// -----------------------------------------------------------------------------
// Hilfsfunktionen
// -----------------------------------------------------------------------------
const YAML_SPECIAL_CHARS = /[:#\[\]{}&*!|>'"%@`]/;

const isActive = (obj) => Boolean(obj && obj.active !== false);
const hasOwn = (obj, key) => Object.prototype.hasOwnProperty.call(obj || {}, key);
const entriesWithPrefix = (obj, prefix) => Object.keys(obj || {})
  .filter((key) => key.startsWith(prefix) && hasOwn(obj, key))
  .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));
const asText = (value) => value == null ? "" : String(value).trim();
const indexedValue = (values, index) => Number.isInteger(index) ? (values?.[index] ?? null) : null;
const mdCell = (value) => asText(value).replace(/\|/g, "\\|").replace(/\r?\n/g, " ");

const yamlEscape = (val) => {
  const str = asText(val);
  return YAML_SPECIAL_CHARS.test(str) ? `"${str.replace(/"/g, '\\"')}"` : str;
};

function joinVaultPath(base, sub) {
  return tp.obsidian.normalizePath([base, sub].filter(Boolean).join("/"));
}

async function readVaultJson(relativePath, description) {
  const cleanPath = tp.obsidian.normalizePath(relativePath);
  let raw;
  try {
    raw = await app.vault.adapter.read(cleanPath);
  } catch (error) {
    throw new Error(`${description} konnte nicht gelesen werden: ${cleanPath}\n${error.message}`);
  }
  try {
    return JSON.parse(raw);
  } catch (error) {
    throw new Error(`${description} enthält ungültiges JSON: ${cleanPath}\n${error.message}`);
  }
}

async function askRequired(message, defaultValue) {
  let answer = await tp.system.prompt(message, defaultValue);
  while (!asText(answer)) {
    if (answer === null) throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
    answer = await tp.system.prompt(message, defaultValue);
  }
  return asText(answer);
}

async function askList(firstPrompt, nextPrompt, mandatory = false) {
  const results = [];
  if (mandatory) {
    results.push(await askRequired(firstPrompt));
  }
  const promptText = nextPrompt || firstPrompt;
  while (true) {
    const val = await tp.system.prompt(promptText);
    if (!asText(val)) break;
    results.push(asText(val));
  }
  return results;
}

async function chooseRequired(pool, debugName = "Unbekannter Knoten") {
  if (!pool) {
    throw new Error(`Ungültige Auswahlkonfiguration (${debugName}): Pool-Objekt fehlt.`);
  }

  // 1. Fester Einzelwert (z. B. "value": "Arbeitsplatz auf A" ohne label-Array)
  if (typeof pool.value === "string" && !Array.isArray(pool.label)) {
    return asText(pool.value);
  }

  // 2. Mehrere feste Einzelwerte ohne label-Array (optional, falls "value": ["Tag1", "Tag2"])
  if (Array.isArray(pool.value) && !Array.isArray(pool.label)) {
    return pool.value.map((v) => asText(v));
  }

  // 3. Reguläre Auswahl über Suggester
  if (!Array.isArray(pool.value) || !Array.isArray(pool.label)) {
    throw new Error(
      `Ungültige Auswahlkonfiguration in "${debugName}": label/value müssen Arrays sein (gefunden: value=${typeof pool.value}, label=${typeof pool.label}).`
    );
  }

  const selected = await tp.system.suggester(pool.label, pool.value, false, pool.prompt);
  if (selected === null || selected === undefined) {
    throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
  }

  // Manuelle Texteingabe: Mehrfacheingabe NUR, wenn "multipleManual": true gesetzt ist
  if (selected === pool.value[pool.manualEntryNumber]) {
    if (pool.multipleManual === true) {
      return await askList(pool.input, pool.input1, true);
    }
    return await askRequired(pool.input);
  }

  return asText(selected);
}

function buildRecord(config, value, extra = {}) {
  return {
    config,
    value,
    printValue: config.printValue || "",
    unknown: indexedValue(config.value, config.unknownEntryNumber),
    nonExist: indexedValue(config.value, config.nonExistEntryNumber),
    ...extra
  };
}

function pushChosenRecords(records, config, chosen, extra = {}) {
  const values = Array.isArray(chosen) ? chosen : [chosen];
  for (const val of values) {
    records.push(buildRecord(config, val, extra));
  }
  return values[0];
}

// Ermittelt zu den gewählten Values auch die zugehörigen Labels aus dem Pool-Objekt
function extractChosenLabels(pool, chosen) {
  const items = Array.isArray(chosen) ? chosen : [chosen];
  const labels = [];
  for (const val of items) {
    if (val === null || val === undefined || val === "") continue;
    labels.push(val);
    if (pool && Array.isArray(pool.value) && Array.isArray(pool.label)) {
      const idx = pool.value.indexOf(val);
      if (idx !== -1 && pool.label[idx] !== undefined && pool.label[idx] !== val) {
        labels.push(pool.label[idx]);
      }
    }
  }
  return labels;
}

// Prüft, ob ein Knoten aktiv ist und auf dependsOnLabel / dependsOnAllLabels passt
function matchesDependency(node, contextRecords, currentRecords) {
  if (!node || !isActive(node)) return false;
  if (!node.dependsOnLabel && !node.dependsOnAllLabels) return true;

  const allRecords = [...contextRecords, ...currentRecords];

  const hasMatch = (target) =>
    allRecords.some((rec) => {
      const labels = Array.isArray(rec.chosenLabel) ? rec.chosenLabel : [rec.chosenLabel];
      return labels.includes(target) || rec.value === target;
    });

  // 1. ODER-Prüfung (mindestens eines aus dependsOnLabel muss zutreffen)
  if (node.dependsOnLabel) {
    const allowedAny = Array.isArray(node.dependsOnLabel)
      ? node.dependsOnLabel
      : [node.dependsOnLabel];

    if (!allowedAny.some((target) => hasMatch(target))) {
      return false;
    }
  }

  // 2. UND-Prüfung (ALLE aus dependsOnAllLabels müssen zutreffen)
  if (node.dependsOnAllLabels) {
    const requiredAll = Array.isArray(node.dependsOnAllLabels)
      ? node.dependsOnAllLabels
      : [node.dependsOnAllLabels];

    if (!requiredAll.every((target) => hasMatch(target))) {
      return false;
    }
  }

  return true;
}

// Findet ALLE passenden Unterzweige:
// - Exakte Treffer & kommagetrennte Listen
// - "always": Wird IMMER zusätzlich ausgeführt (außer bei inexistent/unbekannt)
// - "*": Fallback nur, wenn kein spezifischer Treffer gefunden wurde
function resolveBranch(branchMap, chosenValue) {
  if (!branchMap || !isActive(branchMap) || !chosenValue) return null;

  if (chosenValue === "inexistent" || chosenValue === "unbekannt") {
    return null;
  }

  const matchedBranches = [];

  // 1. Spezifische Treffer (exakt oder kommagetrennte Liste)
  for (const [key, config] of Object.entries(branchMap)) {
    if (key === "active" || key === "*" || key === "always") continue;

    const keys = key.split(",").map((k) => k.trim());
    if (key === chosenValue || keys.includes(chosenValue)) {
      if (Array.isArray(config)) {
        matchedBranches.push(...config);
      } else if (config && typeof config === "object") {
        matchedBranches.push(config);
      }
    }
  }

  // 2. Fallback "*", NUR wenn kein spezifischer Treffer gefunden wurde
  if (matchedBranches.length === 0 && branchMap["*"] !== undefined) {
    const fallback = branchMap["*"];
    if (Array.isArray(fallback)) {
      matchedBranches.push(...fallback);
    } else if (fallback && typeof fallback === "object") {
      matchedBranches.push(fallback);
    }
  }

  // 3. "always": Wird IMMER ausgeführt (egal ob spezifischer Treffer oder "*")
  if (branchMap["always"] !== undefined) {
    const alwaysBlock = branchMap["always"];
    if (Array.isArray(alwaysBlock)) {
      matchedBranches.push(...alwaysBlock);
    } else if (alwaysBlock && typeof alwaysBlock === "object") {
      matchedBranches.push(alwaysBlock);
    }
  }

  return matchedBranches.length > 0 ? matchedBranches : null;
}

// Sucht auf einem Knoten den ersten Schlüssel, der mit "selection" beginnt (z. B. selection, selection0, selection1, ...)
function getSelectionBranch(node) {
  if (!node || typeof node !== "object") return null;
  const selKeys = Object.keys(node)
    .filter((key) => /^selection\d*$/.test(key) && hasOwn(node, key))
    .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));
  return selKeys.length > 0 ? node[selKeys[0]] : null;
}

// Prüft, ob ein Knoten selbst ein auswählbares Element ist (hat label/value-Arrays oder festen value-Wert)
function isSelectableNode(node) {
  if (!node || typeof node !== "object") return false;
  return (
    (Array.isArray(node.label) && Array.isArray(node.value)) ||
    typeof node.value === "string" ||
    (Array.isArray(node.value) && !Array.isArray(node.label))
  );
}

// Rekursive Verarbeitung eines einzelnen Knotens über beliebig viele Ebenen (selection0 -> selection1 -> selection2 ...)
async function processNode(node, debugPath, records, state, allowExpansion = false, contextRecords = []) {
  if (!matchesDependency(node, contextRecords, records)) return;

  // Fall A: Der Knoten ist eine direkte Abfrage oder ein fester Wert
  if (isSelectableNode(node)) {
    const chosen = await chooseRequired(node, debugPath);
    const extra = {
      slotIndex: state.slotIndex++,
      chosenLabel: extractChosenLabels(node, chosen)
    };
    if (allowExpansion && node.meta === false) {
      extra.isExpansion = true;
    }
    const primaryValue = pushChosenRecords(records, node, chosen, extra);

    // Prüfen, ob darunter ein weiterer selection<N>-Block hängt
    const branchMap = getSelectionBranch(node);
    const matchedBranches = resolveBranch(branchMap, primaryValue);
    if (!matchedBranches) return;

    for (let i = 0; i < matchedBranches.length; i++) {
      await processNode(
        matchedBranches[i],
        `${debugPath}.selection[${i}]`,
        records,
        state,
        allowExpansion,
        contextRecords
      );
    }
    return;
  }

  // Fall B: Der Knoten ist ein Container/Gruppe mit mehreren benannten Untereinträgen
  const reservedKeys = new Set(["active", "dependsOnLabel", "dependsOnAllLabels", "meta"]);
  const childKeys = Object.keys(node)
    .filter((key) => !reservedKeys.has(key) && !/^selection\d*$/.test(key))
    .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));

  for (const childKey of childKeys) {
    const childNode = node[childKey];
    if (childNode && typeof childNode === "object") {
      await processNode(
        childNode,
        `${debugPath}.${childKey}`,
        records,
        state,
        allowExpansion,
        contextRecords
      );
    }
  }
}

// Sammelt hierarchische Einträge über beliebig viele Ebenen
async function collectHierarchicalPool(pool, rootPrefix, records, allowExpansion = false, contextRecords = []) {
  if (!isActive(pool)) return;
  const state = { slotIndex: 0 };

  for (const key of entriesWithPrefix(pool, rootPrefix)) {
    await processNode(pool[key], key, records, state, allowExpansion, contextRecords);
  }
}

function shouldPrint(record) {
  return record.value !== "" && record.value !== record.nonExist;
}

function fieldLine(label, value) {
  const cleanLabel = asText(label);
  if (!cleanLabel) return "";
  return `${cleanLabel}${cleanLabel.endsWith(":") ? " " : ": "}${value}\n`;
}

function appendLinks(records, selectedIndexes, contentMark) {
  if (!Array.isArray(selectedIndexes)) return "";
  return records
    .filter((record) => record && selectedIndexes.includes(record.slotIndex) && shouldPrint(record) && record.value !== record.unknown)
    .map((record) => `[[${contentMark} ${record.value}]]`)
    .join(", ");
}

function validUrl(value) {
  try {
    const parsed = new URL(value);
    return parsed.protocol === "http:" || parsed.protocol === "https:";
  } catch (_) {
    return false;
  }
}

async function askValidUrl(promptText) {
  while (true) {
    const rawUrl = await askRequired(promptText);
    if (validUrl(rawUrl)) return rawUrl;
    const withScheme = `https://${rawUrl}`;
    if (validUrl(withScheme)) return withScheme;
    new Notice(`Ungültige URL ("${rawUrl}"). Bitte erneut eingeben.`);
  }
}

// -----------------------------------------------------------------------------
// Konfiguration laden
// -----------------------------------------------------------------------------
if (typeof templatePath !== "string" || typeof jsonPath !== "string") {
  throw new Error("templatePath/jsonPath fehlen. Bitte data/config einbinden und prüfen.");
}
const defaultJson = await readVaultJson(joinVaultPath(templatePath, jsonPath), "Standardkonfiguration");

const noteBasicMap = defaultJson.noteBasicMap || {};
const noteDateMap = defaultJson.noteDateMap || {};
const noteTagsMap = defaultJson.noteTagsMap || {};
const noteSubTitleMap = defaultJson.noteSubTitleMap || {};
const noteMainRangePool = defaultJson.noteMainRangePool;
if (!noteMainRangePool) throw new Error("noteMainRangePool fehlt in default.json.");

// -----------------------------------------------------------------------------
// Notizbereich auswählen (unterstützt "selection" sowie "selection0")
// -----------------------------------------------------------------------------
const noteMainRange = await chooseRequired(noteMainRangePool);
const mainSelectionMap = getSelectionBranch(noteMainRangePool);
const rangeConfig = mainSelectionMap?.[noteMainRange];
if (!rangeConfig?.noteMainRangeValue) {
  throw new Error(`Für den Notizbereich '${noteMainRange}' ist keine JSON-Datei konfiguriert.`);
}
const rangeJson = await readVaultJson(joinVaultPath(templatePath, rangeConfig.noteMainRangeValue), `Konfiguration für ${noteMainRange}`);

// -----------------------------------------------------------------------------
// Gültigkeit und Datum
// -----------------------------------------------------------------------------
const durabilityMap = defaultJson.durabilityMap || {};
const durabilityDateMap = defaultJson.durabilityDateMap || {};
const durabilitySignMap = defaultJson.durabilitySignMap || {};
let durabilityValue = "";
let durabilityDate = "";
let noteSign = "";

if (isActive(durabilityMap)) {
  durabilityValue = await chooseRequired({
    label: [durabilityMap.notePermanentlyLabel, durabilityMap.noteTemporaryLabel],
    value: [durabilityMap.notePermanentlyValue, durabilityMap.noteTemporaryValue],
    prompt: durabilityMap.prompt
  });
  if (durabilityValue === durabilityMap.noteTemporaryValue) {
    const defaultEndDate = tp.date.now(noteBasicMap.dateFormat || "YYYY-MM-DD", "P3M");
    durabilityDate = await askRequired(durabilityDateMap.prompt, defaultEndDate);
    noteSign = durabilitySignMap.noteSignTemporary || "";
  } else {
    noteSign = durabilitySignMap.noteSignPermanently || "";
  }
}

const noteDateNow = tp.date.now(noteBasicMap.dateFormat || "YYYY-MM-DD");

// -----------------------------------------------------------------------------
// Dateiname, Titel und Aliase
// -----------------------------------------------------------------------------
const docIconMap = rangeJson.docIconMap || {};
const docTitleMap = defaultJson.docTitleMap || {};
const noteTitleMap = defaultJson.noteTitleMap || {};
const noteAliasMap = defaultJson.noteAliasMap || {};
const space = noteBasicMap.space !== undefined ? noteBasicMap.space : " ";
let title = tp.file.title;
while (!title || title.startsWith("Untitled")) {
  title = await askRequired(docTitleMap.titleFieldInsert || "Notizname eingeben");
}

const nameParts = [];
if (isActive(docIconMap) && docIconMap.mark) nameParts.push(docIconMap.mark);
if (isActive(durabilitySignMap) && noteSign) nameParts.push(noteSign);
nameParts.push(title);
await tp.file.rename(nameParts.join(space));

let docTitle = "";
if (isActive(noteTitleMap)) docTitle = await askRequired(noteTitleMap.prompt);

const aliases = isActive(noteAliasMap)
  ? await askList(noteAliasMap.prompt0, noteAliasMap.prompt1, noteAliasMap.mandatory)
  : [];

// -----------------------------------------------------------------------------
// Metadaten, Tags und Erweiterte Informationen (rekursiv über selection0..N)
// -----------------------------------------------------------------------------
const generalMeta = [];
await collectHierarchicalPool(defaultJson.noteMetaPool, "noteMeta", generalMeta, false);

const staticMeta = [];
const staticPool = rangeJson.noteMetaDocStaticPool;
if (isActive(staticPool)) {
  for (const key of entriesWithPrefix(staticPool, "noteMetaDocStatic")) {
    const item = staticPool[key];
    if (isActive(item)) {
      staticMeta.push({ printValue: item.printValue || "", value: item.value, nonExist: null, unknown: null });
    }
  }
}

const docMeta = [];
await collectHierarchicalPool(rangeJson.noteMetaDocPool, "noteMetaDoc", docMeta, true, generalMeta);

const docTags = [];
await collectHierarchicalPool(rangeJson.noteMetaDocTagPool, "noteMetaDocTag", docTags, false, [...generalMeta, ...docMeta]);

const expansions = [];
await collectHierarchicalPool(rangeJson.noteExpandPool, "noteExpand", expansions, false, [...generalMeta, ...docMeta]);

// -----------------------------------------------------------------------------
// Externe Quellen (abwechselnd Name und URL)
// -----------------------------------------------------------------------------
const sourcesMap = defaultJson.noteSourcesMap || {};
const sources = [];
if (isActive(sourcesMap)) {
  if (sourcesMap.mandatory) {
    const firstName = await askRequired(sourcesMap.sourceNameFieldInsert0);
    const firstUrl = await askValidUrl(sourcesMap.sourceUrlFieldInsert);
    sources.push({ name: firstName, url: firstUrl });
  }
  const optionalPrompt = sourcesMap.sourceNameFieldInsert1 || sourcesMap.sourceNameFieldInsert0;
  while (true) {
    const sourceName = await tp.system.prompt(optionalPrompt);
    if (!asText(sourceName)) break;
    const sourceUrl = await askValidUrl(sourcesMap.sourceUrlFieldInsert);
    sources.push({ name: asText(sourceName), url: sourceUrl });
  }
}

// -----------------------------------------------------------------------------
// Kurzbeschreibung
// -----------------------------------------------------------------------------
const shortDescriptionMap = defaultJson.shortDescriptionMap || {};
let shortDescriptionContent = "";
if (isActive(shortDescriptionMap)) {
  shortDescriptionContent = shortDescriptionMap.mandatory
    ? await askRequired(shortDescriptionMap.shortDescriptionFieldInsert)
    : asText(await tp.system.prompt(shortDescriptionMap.shortDescriptionFieldInsert));
}

// -----------------------------------------------------------------------------
// Markdown-Ausgabe
// -----------------------------------------------------------------------------
function renderYamlFields(records) {
  const grouped = new Map();
  for (const record of records) {
    const key = asText(record.printValue);
    const val = asText(record.value);
    if (!key || !val) continue;
    if (!grouped.has(key)) grouped.set(key, []);
    grouped.get(key).push(yamlEscape(val));
  }
  let yaml = "";
  for (const [key, values] of grouped.entries()) {
    const cleanKey = key.endsWith(":") ? key.slice(0, -1) : key;
    if (values.length === 1) {
      yaml += `${cleanKey}: ${values[0]}\n`;
    } else {
      yaml += `${cleanKey}:\n${values.map((v) => `  - ${v}`).join("\n")}\n`;
    }
  }
  return yaml;
}

let output = "---\n";

output += renderYamlFields(staticMeta.filter((r) => r.value && r.printValue));
output += renderYamlFields(docMeta.filter((r) => !r.isExpansion && shouldPrint(r)));

if (isActive(durabilityMap)) {
  output += fieldLine(durabilityMap.printValue || "Gültigkeit", yamlEscape(durabilityValue));
  if (durabilityValue === durabilityMap.noteTemporaryValue && durabilityDate) {
    output += fieldLine(durabilityDateMap.printValue || "Gültigkeitsdauer", yamlEscape(durabilityDate));
  }
}
if (isActive(noteDateMap)) {
  output += fieldLine(noteDateMap.createdOn || "Erstellt am", yamlEscape(noteDateNow));
}
output += renderYamlFields(generalMeta.filter(shouldPrint));

if (isActive(noteAliasMap) && aliases.length) {
  output += `${noteAliasMap.alias || "aliases"}:\n${aliases.map((alias) => `  - ${yamlEscape(alias)}`).join("\n")}\n`;
}
if (isActive(noteTagsMap)) {
  output += `${noteTagsMap.tags || "Tags"}:\n  - ${yamlEscape(noteMainRange)}\n`;
  for (const tag of docTags) {
    if (shouldPrint(tag)) output += `  - ${yamlEscape(tag.value)}\n`;
  }
}
output += "---\n\n";

// Haupttitel
if (isActive(noteTitleMap)) output += `# ${docTitle}\n---\n\n`;
else if (isActive(docTitleMap)) output += `# ${title}\n---\n\n`;

// Erweiterte Informationen
const visibleExpansions = expansions.filter(shouldPrint);
const visibleDocExpansions = docMeta.filter((record) => record.isExpansion && shouldPrint(record));
const allExpansions = [...visibleExpansions, ...visibleDocExpansions];

if (isActive(noteSubTitleMap)) {
  output += `## ${noteSubTitleMap.advancedInfoTitle || "Erweiterte Informationen"}\n\n`;
}
if (allExpansions.length > 0) {
  const pool = rangeJson.noteExpandPool || {};
  const groupedExpansions = new Map();

  for (const record of allExpansions) {
    const key = asText(record.printValue);
    if (!groupedExpansions.has(key)) groupedExpansions.set(key, []);
    groupedExpansions.get(key).push(mdCell(record.value));
  }

  output += `| ${pool.tableFirstRowTitle || "Kategorie"} | ${pool.tableSecondRowTitle || "Wert"} |\n|---|---|\n`;
  for (const [category, values] of groupedExpansions.entries()) {
    output += `| ${mdCell(category)} | ${values.join("<br>")} |\n`;
  }
  output += "\n";
}

// Kurzbeschreibung
if (isActive(shortDescriptionMap)) {
  if (shortDescriptionMap.shortDescriptionTitle) {
    output += `## ${shortDescriptionMap.shortDescriptionTitle}\n\n`;
  }
  if (shortDescriptionContent) output += `${shortDescriptionContent}\n\n`;
}

// Beispielinhalt / Ausführliche Informationen
const samplePool = rangeJson.sampleContentPool || {};
if (isActive(noteSubTitleMap)) {
  output += `## ${noteSubTitleMap.detailDescriptionTitle || "Ausführliche Informationen"}\n\n`;
}
if (isActive(samplePool)) {
  for (const key of entriesWithPrefix(samplePool, "sampleContent")) {
    const item = samplePool[key];
    if (isActive(item) && item.value) output += `${item.value}`;
  }
  output += "\n";
}

// Externe Quellen
if (isActive(sourcesMap) && sourcesMap.sourceSubTitle) {
  output += `## ${sourcesMap.sourceSubTitle}\n\n`;
  for (const source of sources) {
    output += `${noteBasicMap.extLink || ""}[${source.name}](${source.url})\n`;
  }
  output += "\n";
}

// -----------------------------------------------------------------------------
// Interne Verweise
// -----------------------------------------------------------------------------
const defaultRefs = defaultJson.internalReferencesMap || {};
const rangeRefs = rangeJson.internalReferencesMap || {};
const contentMark = noteBasicMap.contentMark || "";
const links = [];

const addRefLinks = (refNode, records) => {
  if (!isActive(refNode)) return;
  const selected = appendLinks(records, refNode.select, contentMark);
  if (selected) links.push(selected);
};

if (isActive(defaultRefs)) {
  if (isActive(defaultRefs.durability) && durabilityValue) links.push(`[[${contentMark} ${durabilityValue}]]`);
  if (isActive(defaultRefs.noteMainRange)) links.push(`[[${contentMark} ${noteMainRange}]]`);
  addRefLinks(defaultRefs.noteMeta, generalMeta);
}

if (isActive(rangeRefs)) {
  addRefLinks(rangeRefs.noteMetaDoc, docMeta);
  addRefLinks(rangeRefs.noteMetaDocTag, docTags);
  addRefLinks(rangeRefs.noteExpand, expansions);
}

if (isActive(noteSubTitleMap) && (links.length || isActive(defaultRefs) || isActive(rangeRefs))) {
  output += `## ${noteSubTitleMap.internalSourceTitle || "Interne Verweise"}\n\n`;
}
if (links.length) {
  output += `${links.join(", ")}\n`;
}

tR += output;
%>
