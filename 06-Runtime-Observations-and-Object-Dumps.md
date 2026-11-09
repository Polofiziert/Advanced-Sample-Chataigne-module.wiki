This is an evidence note, not a general API guarantee. It summarizes local experiments captured in [Documentation.md](../Documentation/Documentation.md) while developing this repository's module. Some object-model observations may generalize, but module hierarchy names and callback behavior must be verified in the target Chataigne release.

## `moduleValueChanged` notification behavior

The local notes report that calling `value.set(newValue)` invokes `moduleValueChanged(value)` after the value has changed. This happened when set from script code as well as in response to input. A callback that transmits every value change can therefore create feedback loops.

The source log shows the order:

1. Before `execName_param.set`
2. After `execName_param.set`
3. `handleExecChange` callback entered

Basic callback pattern:

```js
function moduleValueChanged(value) {
  if (!value.isParameter()) {
    script.log("Triggered: " + value.name);
    return;
  }

  script.log(value.name + " = " + value.get());
}
```

Do not assume a `set()` call is silent. If feedback suppression is needed, track update origin/state or compare against the intended output, and verify behavior in the target Chataigne version.

## Observed object categories

The dumps show Chataigne-exposed objects with native-looking metadata such as `_ptr`, `_type`, methods, `name`, and `niceName`.

### Controllable / parameter

An observed Float controllable exposes:

- type and descriptive properties (`type`, `description`, `name`, `niceName`)
- `isParameter`, `getParent`, `setName`, `setAttribute`
- `getControlAddress`, `getScriptControlAdress` (spelling as shown in the dump)
- `getJSONData`, `loadJSONData`
- `get`, `set`, `resetValue`, `getRange`, `setRange`, `hasRange`

The scripting reference uses `getScriptControlAddress()` with the second “d” in “Address”; the object dump has a spelling discrepancy. Prefer the actual documented/runtime method and test it rather than copying the dump spelling blindly.

### Container

An observed container exposes:

- `getChild`, `getParent`, `setName`, `setCollapsed`, `select`
- methods to add triggers and typed parameters
- `addContainer`, `addAutomation`, `removeContainer`, `removeParameter`, `clear`
- `getContainers`, `getControllables`
- control-address and JSON methods
- child items exposed by name in the dump

The example value tree has an `Executors` container, a child container such as `201`, and controls such as `fader201`, `button101`, and `name101`. These are grandMA3-module-specific observed names, not a fixed Chataigne API schema.

## Observed module hierarchy

The large object dump includes module-level parameter and value trees, OSC input/output structures, module script metadata, and the script object. Among observed names are `faderRange`, `learnFromOscInput`, `clearValues`, `resetLearned`, `control`, and `executors`.

The dump is an inspection snapshot, not a guaranteed schema. Native pointer values (`_ptr`) are process-specific and should never be persisted or used as identifiers.

## Fresh object references after tree changes

The module notes contain an implementation comment recommending fresh hierarchy lookup with `getChild()` after external tree changes (such as clearing values) to avoid using stale C++-backed objects. The general scripting reference also says `refreshEnvironment()` resynchronizes `root`, `local`, and related objects.

When removing or rebuilding containers, reacquire affected objects and validate the behavior in the running Chataigne version.

## Protocol defaults and native parameter behavior

The clean OSC module dump in [Documentation.md](../Documentation/Documentation.md#objectdumps) shows a root `networkInterface` Enum (singular), `autoAdd`, `splitArguments`, `useHierarchy`, `autoFeedback`, `colorSendMode`, `booleanSendMode`, and a `clearValues` Trigger, plus nested OSC Input and OSC Outputs controls. This dump does not contain `networkInterfaces` or `deviceName`; the exact protocol tree may still vary by Chataigne version. The dump records descriptions and types but not current values, defaults, or enum choices. See the full inventory in [01_module_system.md](./01_module_system.md#osc-base-module-parameter-tree-observed-in-a-clean-module).

The same test displayed the example's own `Enabled` parameter in the module Parameters panel. It is distinct from the protocol-owned OSC options. This shared generic name is confusing, so the example now calls its custom switch `Example Enabled`; a name collision is not established as the cause of the crash below.

The grandMA3 module in this repository has an `init()` workaround for `clearValues`: it removes the inherited `clearValues` parameter and adds a custom trigger, then handles the matching parameter callback to clear only selected learned-value containers. This is evidence that the default action can conflict with custom values in this project. It does not establish a general override contract for every module type or Chataigne release. See [01_module_system.md](./01_module_system.md#protocol-owned-parameters-versus-custom-module-parameters).

## Unresolved crash after editing OSC parameters

The user reported a crash in Chataigne **1.10.4 on macOS** after changing the OSC options `autoAdd`, `splitArguments`, `useHierarchy`, `autoFeedback`, and the example's custom `Enabled` setting. OSC input was active and its Network Interface was set to `Auto`. The user could not retrieve a complete report from the crashed application; the supplied stack was transcribed from the screenshot and may contain OCR errors.

The visible stack starts with Chataigne/JUCE crash handling, then shows `abort`, C++/Objective-C termination and rethrow frames, and AppKit's `-[NSApplication _handleEvent:]` / event loop. This is evidence of an uncaught native Objective-C exception propagating through UI event handling, but the original exception and throw site are absent. It does **not** identify which parameter, module code, or callback caused the crash, nor does it rule out an OSC/network-related event happening concurrently.

The strongest new test condition is that the OSC input was active while the parameters were being edited, with interface selection on `Auto`. Test whether a live receiver/interface interaction is required before spending time on the custom script callbacks. This remains a hypothesis, not a diagnosis.

Useful hypotheses to test:

1. Changing an inherited OSC option while the OSC receiver is active reaches a native listener, interface, or UI update path that throws.
2. Incoming OSC traffic or a callback/value-tree mutation coincides with the parameter edit.
3. A custom script callback contributes. The example's custom `Enabled` name was ambiguous and has been renamed `Example Enabled`; a name collision is not demonstrated.
4. The crash is specific to the Chataigne 1.10.4 build, project state, or an unrelated macOS event.

Suggested investigation sequence:

1. Keep the current session unchanged and make a duplicate before testing. If Chataigne restarts, preserve any recovered/backup copy instead of overwriting it.
2. In a new blank session with one OSC module and no custom scripts, keep OSC input disabled. Change exactly one inherited option per fresh run.
3. Repeat with OSC input enabled, first with no messages sent and then with controlled OSC traffic. Keep the interface on `Auto` for one run; if available, test a specific interface separately.
4. Add the custom module/scripts back one at a time. Compare scripts disabled/enabled, and test the custom `Example Enabled` parameter separately from inherited options.
5. Record the first setting and smallest sequence that reproduces the crash, whether input was active, interface choice, and whether traffic was present. A full **Copy All** report and exact macOS version would help; the current trace lacks the source exception.
6. Only after a minimal reproduction, decide whether to work around module behavior or report a Chataigne/native OSC issue.

Do not conclude that a particular default parameter or the example's JavaScript caused this crash from the current stack alone.

## Runtime feature claims: evidence levels

The local notes explicitly claim `RegExp` and `String.slice` are unavailable; broader claims about the engine are conflicting. See [03_javascript_engine_constraints.md](./03_javascript_engine_constraints.md), and consult the complete raw investigation in [Documentation.md](../Documentation/Documentation.md).
