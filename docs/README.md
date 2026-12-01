# ILUtils

A small library of BepInEx transpiler helpers for Lethal Company mods. It gives you a movable cursor over IL instructions, stack-depth checks, and shorter constructors for common `CodeInstruction` patterns.

## What it does

Harmony gives you a `List<CodeInstruction>` and a `CodeMatcher`. `CodeMatcher` works well when you want to match a pattern once. It is awkward when you want to walk the list, insert a few instructions, keep labels and exception blocks in place, and then move on.

`ILUtils` adds three things:

- `ILStepper` — a cursor that you move through the instruction list. You can find, insert, remove and replace instructions, and every operation can carry labels and exception blocks to the right place.
- `ILPatterns` — stack-depth helpers. Ask how many values an instruction pushes or pops, or find the next index where the stack is empty.
- `CodeInstructionPolyfills` — extensions that build `CodeInstruction` values from a type and a method name, a string such as `"Type:Method"`, a lambda, a field, or a constructor.

Every `Try*` method returns `null` instead of throwing, so a failed match does not break the patch.

## Install

Add the DLL to `BepInEx/plugins/` next to your mod, or reference the project and let the build copy it.

For a project reference, add this to your `.csproj`:

```xml
<Reference Include="ILUtils">
  <HintPath>libs/ILUtils/ILUtils.dll</HintPath>
  <Private>false</Private>
</Reference>
```

`Private=false` keeps the DLL out of your own build output. The game loads one copy from `BepInEx/plugins/`.

If you publish on Thunderstore, declare the dependency:

```toml
[package.dependencies]
BepInEx-BepInExPack = "5.4.2100"
```

## Use

Create a stepper inside a transpiler:

```csharp
static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions, ILGenerator generator, MethodBase original)
{
    var stepper = new ILStepper(instructions, generator, original);

    stepper.GotoIL(code => code.opcode == OpCodes.Ldarg_0);
    stepper.InsertIL(new CodeInstruction(OpCodes.Nop));

    return stepper.Instructions;
}
```

`GotoIL` moves the cursor and throws when nothing matches. `InsertIL` uses the cursor as its index and moves the cursor past the new instructions. Return `stepper.Instructions` when you are done.

| Type | Use it for |
| --- | --- |
| `ILStepper` | Walking the list, then inserting, removing or replacing instructions without breaking labels or blocks. |
| `ILPatterns` | Checking that a patch leaves the stack balanced, and finding the next safe insertion point. |
| `CodeInstructionPolyfills` | Writing `Call`, `LoadField`, `StoreField` and `CallConstructor` without spelling out the full signature. |

The `Try*` methods return `null` on a miss. The plain methods throw. Use the `Try*` form when the match may legitimately fail.

Insert and remove calls take `shiftCurrentIndex`, `pinLabels` and `pinBlocks` flags. Set `pinLabels` and `pinBlocks` when the instructions you touch may carry a label or sit inside a `try` block.

## Uninstall

Remove the `ILUtils.dll` reference and the Thunderstore dependency. Delete the DLL from `BepInEx/plugins/` if no other mod needs it.

## Development

```sh
dotnet build
```

The project targets `netstandard2.1` and builds against BepInEx 5.4. The package metadata lives in `Directory.Build.props`.

## License

MIT. See [`LICENSE.md`](LICENSE.md).

The bundled Cecil, Harmony and HarmonyX assemblies keep their own licenses. See `LICENSE.Cecil.md`, `LICENSE.Harmony.md` and `LICENSE.HarmonyX.md`.
