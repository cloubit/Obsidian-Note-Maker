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
const poolKeysWithPrefix = (obj, prefix) => entriesWithPrefix(obj, prefix)
  .filter((key) => key === prefix || /^\d+$/.test(key.slice(prefix.length)));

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

  // NEU: Direkte Auswahl aus bestehenden Vault-Notizen
    if (pool.vaultLookup === true) {
    const rawQuery = pool.vaultLookupQuery ?? pool.vaultLookupRange;
    const queries = Array.isArray(rawQuery)
      ? rawQuery.map((q) => asText(q)).filter(Boolean)
      : [asText(rawQuery)].filter(Boolean);

    const matchesSingleQuery = (f, queryFilter) => {
      const cache = app.metadataCache.getFileCache(f);
      if (!cache) return false;

      const fm = cache.frontmatter || {};
      const inlineTags = (cache.tags || []).map((t) => t.tag.toLowerCase());

      // Fall A: Gezieltes Frontmatter-Feld wie "Geräte-Kategorie:" oder "Bereich: Infrastruktur"
      if (queryFilter.includes(":")) {
        const [rawKey, ...rest] = queryFilter.split(":");
        const key = rawKey.trim();
        const expectedVal = rest.join(":").trim().toLowerCase();

        const actualKey = Object.keys(fm).find(
          (k) => k.toLowerCase() === key.toLowerCase()
        );
        if (!actualKey) return false;

        const valStr = Array.isArray(fm[actualKey])
          ? fm[actualKey].join(" ")
          : String(fm[actualKey] ?? "");

        return valStr.replace(/[\[\]]/g, "").toLowerCase().includes(expectedVal);
      }

      // Fall B: Allgemeiner Suchbegriff in Frontmatter & Tags
      const target = queryFilter.replace(/^#/, "").toLowerCase();
      const fmText = JSON.stringify(fm).toLowerCase();
      const hasInlineTag = inlineTags.some((t) => t.replace(/^#/, "").includes(target));

      return fmText.includes(target) || hasInlineTag;
    };

    const matchingFiles = app.vault
      .getMarkdownFiles()
      .filter((f) => {
        if (queries.length === 0) return true;
        // ODER-Verknüpfung: Mindestens eine Query aus dem Array muss zutreffen
        return queries.some((q) => matchesSingleQuery(f, q));
      })
      .map((f) => f.basename)
      .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));

    const labels = [...matchingFiles, "✏️ Neuen Namen manuell eintragen"];
    const values = [...matchingFiles, "__MANUAL__"];

        // 1. Mehrfachauswahl im Vault-Lookup
    if (pool.multipleManual === true) {
      const selectedValues = [];
      const remainingLabels = [...(pool.label || labels)];
      const remainingValues = [...(pool.value || values)];

      while (remainingLabels.length > 0) {
        const canSkip = selectedValues.length === 0 && pool.mandatory === false;
        const doneLabel = canSkip ? "⏭️ Überspringen (leer lassen)" : "✅ Auswahl abschließen";
        const displayLabels = [doneLabel, ...remainingLabels];
        const displayValues = ["__DONE__", ...remainingValues];

        const chosen = await tp.system.suggester(
          displayLabels,
          displayValues,
          false,
          `${pool.prompt} (${selectedValues.length} ausgewählt)`
        );

        if (chosen === null || chosen === undefined) {
          throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
        }

        if (chosen === "__DONE__") {
          if (selectedValues.length === 0 && pool.mandatory !== false) {
            new Notice("Bitte mindestens einen Eintrag auswählen!");
            continue;
          }
          break;
        }

        let val = "";
        if (chosen === "__MANUAL__") {
          if (pool.mandatory === false) {
            const answer = await tp.system.prompt(pool.input);
            if (answer === null) throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
            val = asText(answer);
          } else {
            val = await askRequired(pool.input);
          }
        } else {
          val = asText(chosen);
        }

        if (val && !selectedValues.includes(val)) {
          selectedValues.push(val);
        }

        if (chosen !== "__MANUAL__") {
          const pos = remainingValues.indexOf(chosen);
          if (pos !== -1) {
            remainingLabels.splice(pos, 1);
            remainingValues.splice(pos, 1);
          }
        }
      }

      return selectedValues;
    }

    // 2. Einzelauswahl im Vault-Lookup
    const isOptional = pool.mandatory === false;
    const baseLabels = pool.label || labels;
    const baseValues = pool.value || values;
    const displayLabels = isOptional ? ["⏭️ Überspringen (leer lassen)", ...baseLabels] : baseLabels;
    const displayValues = isOptional ? ["__SKIP__", ...baseValues] : baseValues;

    const singleChoice = await tp.system.suggester(displayLabels, displayValues, false, pool.prompt);
    if (singleChoice === null || singleChoice === undefined) {
      throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
    }
    if (singleChoice === "__SKIP__") {
      return "";
    }
    if (singleChoice === "__MANUAL__") {
      if (pool.mandatory === false) {
        const answer = await tp.system.prompt(pool.input);
        if (answer === null) throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
        return asText(answer);
      }
      return await askRequired(pool.input);
    }
    return asText(singleChoice);
  }

  // 1. Fester Einzelwert (z. B. "value": "Arbeitsplatz auf A" ohne label-Array)
  if (typeof pool.value === "string" && !Array.isArray(pool.label)) {
    return asText(pool.value);
  }
  // 2. Mehrere feste Einzelwerte ohne label-Array (optional, falls "value": ["Tag1", "Tag2"])
  if (Array.isArray(pool.value) && !Array.isArray(pool.label)) {
    return pool.value.map((v) => asText(v));
  }
  // 3. Direkte Texteingabe, wenn nur "prompt" definiert ist (ohne label/value)
    if (typeof pool.prompt === "string" && !Array.isArray(pool.label) && pool.value === undefined) {
    if (pool.mandatory === false) {
      const answer = await tp.system.prompt(pool.prompt);
      if (answer === null) throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
      return asText(answer);
    }
    return await askRequired(pool.prompt);
  }

  // 4. Reguläre Auswahl über Suggester
  if (!Array.isArray(pool.value) || !Array.isArray(pool.label)) {
    throw new Error(
      `Ungültige Auswahlkonfiguration in "${debugName}": label/value müssen Arrays sein (gefunden: value=${typeof pool.value}, label=${typeof pool.label}).`
    );
  }

  const manualIdx = typeof pool.manualEntryNumber === "number" ? pool.manualEntryNumber : -1;
  const unknownIdx = typeof pool.unknownEntryNumber === "number" ? pool.unknownEntryNumber : -1;
  const nonExistIdx = typeof pool.nonExistEntryNumber === "number" ? pool.nonExistEntryNumber : -1;

  // NEU: Mehrfachauswahl aus Liste UND manueller Eingabe kombiniert (bei multipleManual: true)
  if (pool.multipleManual === true) {
    const selectedList = [];
    const indices = pool.value.map((_, i) => i);

    while (true) {
      const currentLabels =
        selectedList.length > 0 ? ["✅ Auswahl abschließen", ...pool.label] : pool.label;
      const currentIndices =
        selectedList.length > 0 ? ["__DONE__", ...indices] : indices;

      const chosenIdx = await tp.system.suggester(
        currentLabels,
        currentIndices,
        false,
        `${pool.prompt} (${selectedList.length} gewählt)`
      );

      if (chosenIdx === null || chosenIdx === undefined) {
        throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
      }
      if (chosenIdx === "__DONE__") break;

      // "unbekannt" oder "inexistent" beendet sofort und gibt den Sonderwert zurück
      if (chosenIdx === unknownIdx || chosenIdx === nonExistIdx) {
        return asText(pool.value[chosenIdx]);
      }

      // Manuelle Eingabe eines weiteren Namens
      if (chosenIdx === manualIdx) {
        const manualName = await askRequired(pool.input);
        if (!selectedList.includes(manualName)) selectedList.push(manualName);
        continue;
      }

      // Vordefinierter Eintrag aus der Liste (z. B. "Jon Doe")
      const chosenVal = asText(pool.value[chosenIdx]);
      if (!selectedList.includes(chosenVal)) {
        selectedList.push(chosenVal);
      }
    }

    return selectedList;
  }

  // Einzelauswahl (wenn multipleManual nicht gesetzt ist)
  const isOptional = pool.mandatory === false;
  const displayLabels = isOptional ? ["⏭️ Überspringen (leer lassen)", ...pool.label] : pool.label;
  const displayIndices = isOptional ? ["__SKIP__", ...pool.value.map((_, i) => i)] : pool.value.map((_, i) => i);

  const idx = await tp.system.suggester(displayLabels, displayIndices, false, pool.prompt);
  if (idx === null || idx === undefined) {
    throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
  }
  if (idx === "__SKIP__") {
    return "";
  }

  if (idx === manualIdx) {
    if (pool.mandatory === false) {
      const answer = await tp.system.prompt(pool.input);
      if (answer === null) throw new Error("Notizerstellung durch den Benutzer abgebrochen.");
      return asText(answer);
    }
    return await askRequired(pool.input);
  }

  return asText(pool.value[idx]);
} // <--- Ende von chooseRequired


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

function pushChosenRecords(records, config, chosen, extra = {}, contextRecords = []) {
  const values = Array.isArray(chosen) ? chosen : [chosen];
  const liveContext = typeof buildContext === "function" ? buildContext() : contextRecords;
  const activeContext = [...liveContext, ...records];

  let firstResolved = null;

  for (const val of values) {
    const resolvedValues = resolveDynamicValues(val, activeContext);
    for (const resolvedVal of resolvedValues) {
      if (firstResolved === null) firstResolved = resolvedVal;
      records.push(buildRecord(config, resolvedVal, extra));
    }
  }

  return firstResolved ?? values[0];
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

  if (
    !node.dependsOnLabel &&
    !node.dependsOnAllLabels &&
    !node.excludeLabels &&
    !node.excludeAllLabels
  ) {
    return true;
  }

  const allRecords = [...contextRecords, ...currentRecords];

  const hasMatch = (target) => {
    const cleanTarget = asText(target).toLowerCase();
    return allRecords.some((rec) => {
      const labels = Array.isArray(rec.chosenLabel) ? rec.chosenLabel : [rec.chosenLabel];
      const values = Array.isArray(rec.value) ? rec.value : [rec.value];
      return [...labels, ...values].some(
        (item) => asText(item).toLowerCase() === cleanTarget
      );
    });
  };

  // 0a. AUSSCHLUSS ODER-Prüfung (sobald EINES aus excludeLabels zutrifft -> überspringen)
  if (node.excludeLabels) {
    const blockedAny = Array.isArray(node.excludeLabels)
      ? node.excludeLabels
      : [node.excludeLabels];

    if (blockedAny.some((target) => hasMatch(target))) {
      return false;
    }
  }

  // 0b. AUSSCHLUSS UND-Prüfung (nur wenn ALLE aus excludeAllLabels zutreffen -> überspringen)
  if (node.excludeAllLabels) {
    const blockedAll = Array.isArray(node.excludeAllLabels)
      ? node.excludeAllLabels
      : [node.excludeAllLabels];

    if (blockedAll.every((target) => hasMatch(target))) {
      return false;
    }
  }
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

// Findet ALLE passenden Unterzweige
function resolveBranch(branchMap, chosenValue) {
  if (!branchMap || !isActive(branchMap) || !chosenValue) return null;

  if (chosenValue === "inexistent" || chosenValue === "unbekannt") {
    return null;
  }

  const matchedBranches = [];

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

  if (matchedBranches.length === 0 && branchMap["*"] !== undefined) {
    const fallback = branchMap["*"];
    if (Array.isArray(fallback)) {
      matchedBranches.push(...fallback);
    } else if (fallback && typeof fallback === "object") {
      matchedBranches.push(fallback);
    }
  }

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

function getSelectionBranch(node) {
  if (!node || typeof node !== "object") return null;
  const selKeys = Object.keys(node)
    .filter((key) => /^selection\d*$/.test(key) && hasOwn(node, key))
    .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));
  return selKeys.length > 0 ? node[selKeys[0]] : null;
}

function isSelectableNode(node) {
  if (!node || typeof node !== "object") return false;
  return (
    node.vaultLookup === true ||
    (Array.isArray(node.label) && Array.isArray(node.value)) ||
    typeof node.value === "string" ||
    (Array.isArray(node.value) && !Array.isArray(node.label)) ||
    typeof node.prompt === "string"
  );
}

// Rekursive Verarbeitung eines einzelnen Knotens über beliebig viele Ebenen
async function processNode(node, debugPath, records, state, allowExpansion = false, contextRecords = []) {
  if (!matchesDependency(node, contextRecords, records)) return;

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

    const chosenValues = (Array.isArray(chosen) ? chosen : [chosen])
      .map((v) => asText(v))
      .filter(Boolean);
    if (chosenValues.length === 0 && primaryValue) {
      chosenValues.push(asText(primaryValue));
    }

    const selectionKeys = Object.keys(node)
      .filter((k) => /^selection\d*$/.test(k))
      .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));

    for (const selKey of selectionKeys) {
      const branchMap = node[selKey];
      if (!branchMap || typeof branchMap !== "object") continue;

      const branchesToRun = [];
      const seenBranches = new Set();

      for (const val of chosenValues) {
        const matched = resolveBranch(branchMap, val);
        if (Array.isArray(matched)) {
          for (const branchNode of matched) {
            if (branchNode && !seenBranches.has(branchNode)) {
              seenBranches.add(branchNode);
              branchesToRun.push(branchNode);
            }
          }
        }
      }

      for (let i = 0; i < branchesToRun.length; i++) {
        const branch = branchesToRun[i];

        if (branch.perItem === true && chosenValues.length > 0) {
          for (const singleItem of chosenValues) {
            if (singleItem === "unbekannt" || singleItem === "inexistent") continue;

            const beforeCount = records.length;
            const itemBranch = JSON.parse(
              JSON.stringify(branch).replace(/\{\{item\}\}/g, singleItem)
            );
            await processNode(
              itemBranch,
              `${debugPath}.${selKey}[${i}](${singleItem})`,
              records,
              state,
              allowExpansion,
              contextRecords
            );

            if (branch.combineWithParent === true && records.length > beforeCount) {
              const versionRec = records.pop();
              const parentRec = records.find((r) => asText(r.value) === singleItem);

              if (
                parentRec &&
                versionRec &&
                shouldPrint(versionRec) &&
                versionRec.value !== versionRec.unknown
              ) {
                parentRec.value = `${singleItem} ${versionRec.value}`;
              }
            }
          }
        } else {
          await processNode(
            branch,
            `${debugPath}.${selKey}[${i}]`,
            records,
            state,
            allowExpansion,
            contextRecords
          );
        }
      }
    }
    return;
  }

  const reservedKeys = new Set([
    "active",
    "dependsOnLabel",
    "dependsOnAllLabels",
    "excludeLabels",
    "excludeAllLabels",
    "meta"
  ]);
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
// Alle Ziel-Arrays initialisieren
const generalMeta = [];
const staticMeta = [];
const docMeta = [];
const docTags = [];
const expansionTables = []; // Speichert pro noteExpandPool eine eigene Tabelle
const internalRefs = [];

const buildContext = (...extraArrays) => [
  ...(durabilityValue ? [{ value: durabilityValue, chosenLabel: [durabilityValue] }] : []),
  ...(noteMainRange ? [{ value: noteMainRange, chosenLabel: [noteMainRange] }] : []),
  ...staticMeta,
  ...generalMeta,
  ...docMeta,
  ...docTags,
  ...expansionTables.flatMap((t) => t.records),
  ...internalRefs,
  ...extraArrays.flat()
];

// Sammelt hierarchische Einträge über beliebig viele Ebenen
async function collectHierarchicalPool(pool, arg2, arg3, arg4, arg5) {
  let records, allowExpansion, contextRecords;

  if (typeof arg2 === "string") {
    records = arg3;
    allowExpansion = Boolean(arg4);
    contextRecords = Array.isArray(arg5) ? arg5 : [];
  } else {
    records = arg2;
    allowExpansion = Boolean(arg3);
    contextRecords = Array.isArray(arg4) ? arg4 : [];
  }

  if (!isActive(pool) || !Array.isArray(records)) return;
  const state = { slotIndex: 0 };

  const keys = Object.keys(pool)
    .filter((key) => {
      const val = pool[key];
      return val && typeof val === "object" && !Array.isArray(val);
    })
    .sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));

  for (const key of keys) {
    await processNode(pool[key], key, records, state, allowExpansion, contextRecords);
  }
}

async function collectAllPoolsWithPrefix(jsonObj, prefix, records, allowExpansion) {
  if (!jsonObj || typeof jsonObj !== "object") return;

  for (const key of poolKeysWithPrefix(jsonObj, prefix)) {
    await collectHierarchicalPool(jsonObj[key], records, allowExpansion, buildContext());
  }
}

async function collectExpansionTables(jsonObj) {
  if (!jsonObj || typeof jsonObj !== "object") return;

  for (const key of poolKeysWithPrefix(jsonObj, "noteExpandPool")) {
    const pool = jsonObj[key];
    if (!isActive(pool)) continue;

    const tableGroup = {
      title: pool.title,
      firstTitle: pool.tableFirstRowTitle || "Kategorie",
      secondTitle: pool.tableSecondRowTitle || "Wert",
      records: []
    };
    expansionTables.push(tableGroup);

    await collectHierarchicalPool(pool, tableGroup.records, true, buildContext());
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

function validUrl(value) {
  try {
    const parsed = new URL(value);
    return parsed.protocol === "http:" || parsed.protocol === "https:";
  } catch (_) {
    return false;
  }
}

// Löst Platzhalter wie "{{durabilityValue}}", "{{title}}", "{{date}}" oder "{{Feldname}}" auf
function resolveDynamicValues(rawValue, contextRecords = []) {
  const text = asText(rawValue);
  if (!text) return [];
  if (!text.includes("{{")) return [rawValue];

  const getScriptVar = (key) => {
    switch (key) {
      case "durabilityValue":
        return typeof durabilityValue !== "undefined" ? asText(durabilityValue) : "";
      case "noteMainRange":
        return typeof noteMainRange !== "undefined" ? asText(noteMainRange) : "";
      case "title":
        return typeof title !== "undefined" ? asText(title) : "";
      case "finalName":
        return typeof finalName !== "undefined" ? asText(finalName) : asText(tp.file.title);
      case "date": {
        const fmt =
          (typeof rangeJson !== "undefined" && rangeJson?.noteBasicMap?.dateFormat) ||
          (typeof noteBasicMap !== "undefined" && noteBasicMap?.dateFormat) ||
          "YYYY-MM-DD";
        return tp.date.now(fmt);
      }
      case "time":
        return tp.date.now("HH:mm");
      case "folder":
        return asText(tp.file.folder(false));
      case "folderPath":
        return asText(tp.file.folder(true));
      case "contentMark":
        return typeof noteBasicMap !== "undefined" ? asText(noteBasicMap.contentMark) : "";
      case "noteSign":
        return typeof noteSign !== "undefined" ? asText(noteSign) : "";
      case "docIcon":
        return typeof docIconMap !== "undefined" && isActive(docIconMap) ? asText(docIconMap.mark) : "";
      default:
        return null;
    }
  };

  const lookupValues = (key) => {
    const scriptVal = getScriptVar(key);
    if (scriptVal !== null) {
      return scriptVal ? [scriptVal] : [];
    }

    return contextRecords
      .filter(
        (ctx) =>
          ctx &&
          shouldPrint(ctx) &&
          ctx.value !== ctx.unknown &&
          (asText(ctx.printValue) === key ||
            (Array.isArray(ctx.chosenLabel) && ctx.chosenLabel.includes(key)))
      )
      .map((ctx) => asText(ctx.value))
      .filter(Boolean);
  };

  const exactMatch = text.match(/^\{\{(.+?)\}\}$/);
  if (exactMatch) {
    return lookupValues(exactMatch[1].trim());
  }

  let unresolved = false;
  const replaced = text.replace(/\{\{(.+?)\}\}/g, (_, rawKey) => {
    const matches = lookupValues(rawKey.trim());
    if (matches.length === 0) {
      unresolved = true;
      return "";
    }
    return matches.join(", ");
  });

  return unresolved ? [] : [replaced];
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

const buildTargetName = (rawTitle) => {
  const parts = [];
  if (isActive(docIconMap) && docIconMap.mark) parts.push(docIconMap.mark);
  if (isActive(durabilitySignMap) && noteSign) parts.push(noteSign);
  parts.push(rawTitle);
  return parts.join(space);
};

const currentPath = tp.file.path(true);
let finalName = buildTargetName(title);

while (true) {
  const normalizedTarget = finalName.toLowerCase();

  // Alle Markdown-Dateien im gesamten Vault auf denselben Namen prüfen (ohne Groß-/Kleinschreibung)
  const existingFile = app.vault.getMarkdownFiles().find(
    (file) => file.path !== currentPath && file.basename.toLowerCase() === normalizedTarget
  );

  if (!existingFile) {
    break;
  }

  new Notice(`Notiz "${finalName}" existiert bereits im Vault (${existingFile.path}).`);
  title = await askRequired(
    `Notiz "${finalName}" existiert bereits unter "${existingFile.path}". Bitte anderen Namen eingeben:`,
    title
  );
  finalName = buildTargetName(title);
}

if (tp.file.title !== finalName) {
  await tp.file.rename(finalName);
}

let docTitle = "";
if (isActive(noteTitleMap)) {
  docTitle = noteTitleMap.mandatory === false
    ? asText(await tp.system.prompt(noteTitleMap.prompt))
    : await askRequired(noteTitleMap.prompt);
}
const aliases = isActive(noteAliasMap)
  ? await askList(noteAliasMap.prompt0, noteAliasMap.prompt1, noteAliasMap.mandatory)
  : [];

// -----------------------------------------------------------------------------
// Metadaten, Tags und Erweiterte Informationen (rekursiv über selection0..N)
// -----------------------------------------------------------------------------
await collectAllPoolsWithPrefix(defaultJson, "noteMetaGeneralPool", generalMeta, true);

// Statische Metadaten (unterstützt jetzt auch noteMetaDocStaticPool0, noteMetaDocStaticPool1, ...)
for (const jsonSrc of [defaultJson, rangeJson]) {
  for (const poolKey of poolKeysWithPrefix(jsonSrc, "noteMetaDocStaticPool")) {
    const staticPool = jsonSrc[poolKey];
    if (isActive(staticPool)) {
      for (const key of entriesWithPrefix(staticPool, "noteMetaDocStatic")) {
        const item = staticPool[key];
        if (isActive(item)) {
          for (const val of resolveDynamicValues(item.value, buildContext())) {
            staticMeta.push({ printValue: item.printValue || "", value: val, nonExist: null, unknown: null });
          }
        }
      }
    }
  }
}

await collectAllPoolsWithPrefix(rangeJson, "noteMetaGeneralPool", generalMeta, true);

// Standard- & Dokument-Metadaten
await collectAllPoolsWithPrefix(defaultJson, "noteMetaPool", docMeta, true);
await collectAllPoolsWithPrefix(rangeJson, "noteMetaPool", docMeta, true);

await collectAllPoolsWithPrefix(defaultJson, "noteMetaDocPool", docMeta, true);
await collectAllPoolsWithPrefix(rangeJson, "noteMetaDocPool", docMeta, true);

// Tags
await collectAllPoolsWithPrefix(defaultJson, "noteMetaDocTagPool", docTags, false);
await collectAllPoolsWithPrefix(rangeJson, "noteMetaDocTagPool", docTags, false);

// Erweiterte Informationen (jeder noteExpandPool0, noteExpandPool1 wird eigene Tabelle)
await collectExpansionTables(defaultJson);
await collectExpansionTables(rangeJson);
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
// Interne Verweise (unterstützt Mehrfach-Pools)
// -----------------------------------------------------------------------------
await collectAllPoolsWithPrefix(defaultJson, "internalReferencesPool", internalRefs, false);
await collectAllPoolsWithPrefix(rangeJson, "internalReferencesPool", internalRefs, false);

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
function renderSectionTitles(obj, fallbackTitles = [], contextRecords = []) {
  if (!obj || typeof obj !== "object") return "";
  const raw = obj.title !== undefined ? obj.title : fallbackTitles;
  const list = Array.isArray(raw) ? raw : [raw];
  const lines = [];

  for (const entry of list) {
    for (const resolved of resolveDynamicValues(entry, contextRecords)) {
      const clean = asText(resolved);
      if (!clean) continue;
      // Wenn bereits "#" am Anfang steht (z. B. "### Untertitel"), exakt so übernehmen; sonst "## " voranstellen
      lines.push(/^#{1,6}\s/.test(clean) ? clean : `## ${clean}`);
    }
  }
  return lines.length > 0 ? `${lines.join("\n\n")}\n\n` : "";
}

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
  const uniqueTags = [
    ...new Set([
      noteMainRange,
      ...docTags.filter(shouldPrint).map((tag) => tag.value)
    ].filter(Boolean))
  ];
  output += `${noteTagsMap.tags || "Tags"}:\n${uniqueTags.map((t) => `  - ${yamlEscape(t)}`).join("\n")}\n`;
}

output += "---\n\n";

// Haupttitel
if (isActive(noteTitleMap)) output += `# ${docTitle}\n---\n\n`;
else if (isActive(docTitleMap)) output += `# ${title}\n---\n\n`;

const rangeBasicMap = rangeJson.noteBasicMap || {};
const hideEmptyTitles = Boolean(
  rangeBasicMap.hideEmptyTitles ?? noteBasicMap.hideEmptyTitles ?? false
);
const renderContext = buildContext();

// -----------------------------------------------------------------------------
// 1. Erweiterte Informationen (jeder Pool mit eigenem title / Untertiteln)
// -----------------------------------------------------------------------------
const visibleDocExpansions = docMeta.filter((record) => record.isExpansion && shouldPrint(record));
const tablesToRender = expansionTables.map((t) => ({
  title: t.title,
  firstTitle: t.firstTitle,
  secondTitle: t.secondTitle,
  records: t.records.filter(shouldPrint)
}));

if (visibleDocExpansions.length > 0) {
  if (tablesToRender.length > 0) {
    tablesToRender[0].records.push(...visibleDocExpansions);
  } else {
    const defaultExpandPool = defaultJson.noteExpandPool || defaultJson.noteExpandPool0 || {};
    const rangeExpandPool = rangeJson.noteExpandPool || rangeJson.noteExpandPool0 || {};
    tablesToRender.push({
      title: rangeExpandPool.title ?? defaultExpandPool.title,
      firstTitle: rangeExpandPool.tableFirstRowTitle || defaultExpandPool.tableFirstRowTitle || "Kategorie",
      secondTitle: rangeExpandPool.tableSecondRowTitle || defaultExpandPool.tableSecondRowTitle || "Wert",
      records: visibleDocExpansions
    });
  }
}

for (const table of tablesToRender) {
  const hasRecords = table.records.length > 0;
  if (!hasRecords && hideEmptyTitles) continue;

  output += renderSectionTitles(table, [], renderContext);

  if (hasRecords) {
    const groupedExpansions = new Map();
    for (const record of table.records) {
      const key = asText(record.printValue);
      if (!groupedExpansions.has(key)) groupedExpansions.set(key, []);
      groupedExpansions.get(key).push(mdCell(record.value));
    }

    output += `| ${table.firstTitle} | ${table.secondTitle} |\n|---|---|\n`;
    for (const [category, values] of groupedExpansions.entries()) {
      output += `| ${mdCell(category)} | ${values.join("<br>")} |\n`;
    }
    output += "\n";
  }
}

// -----------------------------------------------------------------------------
// 2. Kurzbeschreibung (Titel direkt aus shortDescriptionMap.title)
// -----------------------------------------------------------------------------
const activeShortDescMap = rangeJson.shortDescriptionMap || shortDescriptionMap;
if (isActive(activeShortDescMap) && (!hideEmptyTitles || Boolean(shortDescriptionContent))) {
  output += renderSectionTitles(activeShortDescMap, [], renderContext);
  if (shortDescriptionContent) output += `${shortDescriptionContent}\n\n`;
}

// -----------------------------------------------------------------------------
// 3. Beispielinhalt / Ausführliche Informationen (Titel direkt pro sampleContentPool)
// -----------------------------------------------------------------------------
for (const jsonSrc of [defaultJson, rangeJson]) {
  for (const poolKey of poolKeysWithPrefix(jsonSrc, "sampleContentPool")) {
    const samplePool = jsonSrc[poolKey];
    if (!isActive(samplePool)) continue;

    const poolBlocks = [];
    for (const key of entriesWithPrefix(samplePool, "sampleContent")) {
      const item = samplePool[key];
      if (isActive(item) && item.value) {
        const rawBlocks = Array.isArray(item.value) ? item.value : [item.value];
        for (const block of rawBlocks) {
          for (const resolvedBlock of resolveDynamicValues(block, renderContext)) {
            poolBlocks.push(resolvedBlock);
          }
        }
      }
    }

    if (poolBlocks.length > 0 || !hideEmptyTitles) {
      output += renderSectionTitles(samplePool, [], renderContext);
      if (poolBlocks.length > 0) {
        output += `${poolBlocks.join("")}\n`;
      }
    }
  }
}

// -----------------------------------------------------------------------------
// 4. Externe Quellen (Titel direkt aus noteSourcesMap.title)
// -----------------------------------------------------------------------------
const activeSourcesMap = rangeJson.noteSourcesMap || sourcesMap;
if (isActive(activeSourcesMap) && (!hideEmptyTitles || sources.length > 0)) {
  output += renderSectionTitles(activeSourcesMap, [], renderContext);
  if (sources.length > 0) {
    for (const source of sources) {
      output += `${noteBasicMap.extLink || ""}[${source.name}](${source.url})\n`;
    }
    output += "\n";
  }
}

// -----------------------------------------------------------------------------
// 5. Interne Verweise (Titel direkt aus internalReferencesPool)
// -----------------------------------------------------------------------------
const contentMark = asText(noteBasicMap.contentMark);
const linkPrefix = contentMark ? `${contentMark} ` : "";
const allMarkdownFiles = app.vault.getMarkdownFiles();

const links = [
  ...new Set(
    internalRefs
      .filter((rec) => shouldPrint(rec) && rec.value !== rec.unknown)
      .map((rec) => {
        const cleanVal = asText(rec.value);
        const rawWithPrefix = `${linkPrefix}${cleanVal}`;
        const matchedFile = allMarkdownFiles.find(
          (f) =>
            f.basename === rawWithPrefix ||
            f.basename === cleanVal ||
            f.basename.endsWith(` ${cleanVal}`)
        );
        return `[[${matchedFile ? matchedFile.basename : rawWithPrefix}]]`;
      })
  )
];

const activeRefPools = [defaultJson, rangeJson].flatMap((src) =>
  poolKeysWithPrefix(src, "internalReferencesPool")
    .map((k) => src[k])
    .filter(isActive)
);

if ((links.length > 0 || (!hideEmptyTitles && activeRefPools.length > 0))) {
  // Gibt alle definierten "title"-Einträge der aktiven internalReferencesPools aus
  for (const refPool of activeRefPools) {
    output += renderSectionTitles(refPool, [], renderContext);
  }
  if (links.length > 0) {
    output += `${links.join(", ")}\n`;
  }
}

tR += output;
%>
