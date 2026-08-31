# [Resources]

* A list of personality facets and nodes with descriptions can be found [here](https://docs.google.com/spreadsheets/d/1_-p5dK_3EAXu-g0_FUMbe6yIkB8BmALpyU0w5ZL3NYw/edit?usp=sharing).
* In the 'Trait' tab of the sheet, you can also see how vanilla traits modify personality nodes and facets.



# [Trait and Gene Integration]

**Rimpsyche** adjusts pawns' psyche values based on their traits and genes dynamically, without saving any permanent changes.
This means you can add, adjust, or remove trait effects at any time, and these changes will immediately be applied to the psyche, even if the pawn was created before the update.

## Introduction

### **Nodes**

Nodes are the actual values used to calculate a pawn's actions and reactions.
Adjusting a node value is like target shooting with a gun—it's precise and focused. Normally, you only want to adjust nodes with traits.
Nodes have a base range of -1 to 1. I usually use increments of 0.5, but it's not always the case.

### **Facets**

Facets are the building blocks that make up nodes. Different facets combine to form a node.
Changing a facet value is like dropping a bomb—it impacts multiple personality nodes, even if you adjust just one facet. You should only adjust facets when you want to influence the overall tone of a pawn’s personality.
Facets have a base range of -50 to 50. I generally use increments of 25, but this can vary.

## Basic Info

Rimpsyche adjusts both personality nodes and facets by translating their values through a **"scope"** (for nodes) or a **"gate"** (for facets).

The terms **"scope"** and **"gate"** serve the same function but are applied to different elements (personality nodes vs. facets).

When a value is scoped or gated, its original range is adjusted to fit the target scope.
For example, a personality node with a value of 0.5, when scoped from the range of -1 to 1 to 0 to 1, will be interpreted as 0.75.
(0.5 in the original range of -1 to 1, when refitted to the range of 0 to 1, becomes 0.75).

Multiple scopes or gates can be applied to a single node or facet.
In this case, Rimpsyche aggregates the data by using the following formula:

```
aggregatedCenter = Max(all_positiveCenterOffsets) + Min(all_negativeCenterOffsets)  
aggregatedRange = Min(all_ranges)
```

## Adjusting Nodes

### Scope Data

The effect of a trait on a personality node is defined in the `<scope>` section of the node's `PersonalityDef`.
Below is an example of the `<scope>` data for **Rimpsyche_Organization**:

```xml
<scopes>
  <li>
    <traitDefname>Neurotic</traitDefname>
    <degree>1</degree>
    <centerOffset>0.5</centerOffset>
    <range>0.5</range>
  </li>
  <li>
    <traitDefname>Neurotic</traitDefname>
    <degree>2</degree>
    <centerOffset>0.75</centerOffset>
    <range>0.25</range>
  </li>
</scopes>
```
`<scopes>` is a list of traits that affect a personality node.
Each data point in the list consists of the following elements:

* **traitDefname**: The defName of the trait that influences the node. If no trait matches the defName, Rimpsyche will issue a warning.
* **degree**: The trait's degree. This can be omitted if the trait is singular or if its degree is 0.
* **centerOffset**: The center offset to adjust the personality node.
* **range**: The value range for the personality node based on the center offset.

### Example Explanation

Let’s look at the first data point in the above example.
We are influencing the **Organization** personality node with the trait `Neurotic`, degree 1. The degree 1 of `Neurotic` corresponds to the "Neurotic" trait.

* The **centerOffset** is 0.5, and the **range** is 0.5.
  This translates to a range of 0.5 - 0.5 to 0.5 + 0.5, which gives a final range of 0 to 1.

In conclusion, the **"Neurotic"** trait will scope the pawn's **Organization** personality node to a range of 0 to 1, based on the values above.

### Scope Patch

You can patch and add the necessary data to the `<scopes>` section to make your trait affect personality nodes.
Below is an example patch from the **"Bad People"** mod. This operation adds the trait **BadPeople_Evil** as a scoping trait to **Rimpsyche_Compassion** with a range of -1 to 0:

```xml
<Operation Class="PatchOperationConditional">
  <xpath>Defs/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]/scopes</xpath>
  <match Class="PatchOperationAdd">
    <xpath>Defs/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]/scopes</xpath>
    <value>
      <li>
        <traitDefname>BadPeople_Evil</traitDefname>
        <centerOffset>-0.5</centerOffset>
        <range>0.5</range>
      </li>
    </value>
  </match>
  <nomatch Class="PatchOperationAdd">
    <xpath>Defs/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]</xpath>
    <value>
      <scopes>
        <li>
          <traitDefname>BadPeople_Evil</traitDefname>
          <centerOffset>-0.5</centerOffset>
          <range>0.5</range>
        </li>
      </scopes>
    </value>
  </nomatch>
</Operation>
```

## Adjusting Facets

### Trait Gate Data

The effect of a trait on a facet is not exposed to xml and requires assembly to work.
The Gate data is stored in `RimpsycheDatabase.TraitGateDatabase`. You can register your own trait gate using the `RimpsycheDatabase.RegisterTraitGate` method.
```cs
RegisterTraitGate(Pair<string, int> traitPair, List<FacetGate> gate)
```

The traitPair denotes the trait's defname and its degree. For single degree traits, you can input 0.
The arguments for FacetGate is as below

```cs
FacetGate(Facet facet, float centerOffset, float range, int rank = 0)
```

`centerOffset` and `range` is the same with scope.

FacetGate with higher `rank` will override the lower one.

#### Example Usage
```cs
RegisterTraitGate(new Pair<string, int>("Psychopath", 0), new List<FacetGate>
{
    new(Facet.Compassion, -45f, 5f, 5),
    new(Facet.Humbleness, -25f, 25f, 5),
    new(Facet.Integrity, -45f, 5f, 5),
    new(Facet.Volatility, -45f, 5f, 5),
    new(Facet.Pessimism, -25f, 25f),
    new(Facet.Insecurity, -25f, 25f)
});
```




### Gene Gate Data

Similarly, you can assign facet gates to genes.
The Gate data is stored in `RimpsycheDatabase.GeneGateDatabase`. You can register your own trait gate using the `RimpsycheDatabase.RegisterGeneGate` method.

```cs
RegisterGeneGate(string defName, List<FacetGate> gate)
```

The defName denotes the gene's defname. The gate is the same for RegisterTraitGate

#### Example Usage
```cs
RegisterGeneGate("Learning_Slow", new List<FacetGate>
{
    new(Facet.Intellect, -25f, 25f)
});
```
FacetGate with higher `rank` overrides the lower one. This ranked is shared between TraitGate and GeneGate. So you can override GeneGates with TraitGates or vice versa.

## Warnings

Avoid having your scopes or gates "straddle" 0. Instead, keep the scope or gate entirely on the positive or negative side. This is important for the following reasons:

1. **Personality behavior** changes based on the node's sign. Straddling both positive and negative ranges can lead to inconsistent behavior.
2. When aggregating scopes and gates, Rimpsyche treats positive and negative **centerOffsets** separately, assuming their ranges are contained within one side.

## Disposition Considerations

If your trait also affects pawn stats, and if the personality it adjusts influences stats through the **Disposition** module, you should balance the trait's stat adjustments to ensure game balance.
For more information on balancing, check the **'Stats'** tab in the [Disposition documentation](https://docs.google.com/spreadsheets/d/1ytHym94kgx3xUrfnfQne9at1tVXu-EqIXwlaSpmAumo/edit?usp=sharing).



# [Interaction Hook]

You can hook into conversation interaction to run additional functions based on the conversation result. You can use `InteractionHook` function to achieve this. All the information about a conversation is fed to the `InteractionHook` function.
```cs
public static void InteractionHook(Pawn initiator, Pawn recipient, Topic convoTopic, float alignment, float initOpinionOffset, float reciOpinionOffset)
```

Below is an example from the Intimacy integration code.

```cs
[HarmonyPatch(typeof(InteractionWorker_StartConversation), nameof(InteractionWorker_StartConversation.InteractionHook))]
public class Intimacy_StartConversation_InteractionHookPatch
{
    private static void TryGainIntimacy(Pawn pawn, float amount)
    {
        (pawn.needs?.TryGetNeed<Need_Intimacy>())?.GainSocialIntimacy(amount);
    }

    public static bool Prefix(Pawn initiator, Pawn recipient, float initOpinionOffset, float reciOpinionOffset)
    {
        if (initOpinionOffset > 0)
        {
            TryGainIntimacy(initiator, 0.01f);
        }
        if (reciOpinionOffset > 0)
        {
            TryGainIntimacy(recipient, 0.01f);
        }
        return true;

    }
}
```

The code above hooks into `InteractionHook` code to apply `TryGainIntimacy` functino to `initiator` and `recipient` based on the opinion offset evaluated by the conversation. 




# [Saving and Loading Pawn psyche]

This section is for modders who wish to retrieve and override pawn Psyche.

## PsycheData

**Rimpsyche** implements `PsycheData` class which contains all the necessary information to copy and paste a pawn's psyche.
It includes:
```
15 Facet values
InterestScore
mKinsey
orientaionCategory
attraction
sexdrive
memories
```
`memories` is a general term for various pawn relationship memory used in SexualityTracker.

Note that the data does not include Disposition's data. This means the pawn loaded will lose `Sense of Achievement` thoughts, refresh `Resilient Spirit` cooldown, etc.

`PsycheData` inherits `IExposable` which means you can store this data in-game for use.

## Utility functions

To extract a pawn's psyche into `PsycheData` you should use `PsycheDataUtil.GetPsycheData` function.

```cs
public static PsycheData GetPsycheData(Pawn pawn)
```

This function returns the full `PsycheData` of the argument pawn.

In order to inject `PsycheData` to a pawn, you should use `PsycheDataUtil.InjectPsycheData` function.

```cs
public static void InjectPsycheData(Pawn pawn, PsycheData psyche, bool preserveMemory, bool randomizeSexualityIfUndefined)
```

This functions injects the argument `PsycheData` to the argument pawn.

If `preserveMemory` is set to `true`, it will inject the memories along other data. If it is `false`, it will only inject the data other than memories.

You should only inject memories if the source pawn and the target pawn is in the same game, as the memories includes other pawns' thingIDNumber. Injecting memories into a pawn across games will have unexpected consequences.

If you are working without referencing Rimpsyche library directly and would like to avoid referencing the `PsycheData` data type, you can also use harmony to call the below function.

If `randomizeSexualityIfUndefined` is set to `true`, and the PsycheData you are trying to inject has undefined sexuality data (whether from being extracted from child pawn or without Sexuality module active), the sexuality of the pawn will be randomized upon injection if Sexuality module is active. If it is set to `false`, the sexualkty of the pawn will follow the trait, which can ve useful when you have another spurce of truth for pawn sexuality.

```cs
public static string GetSerializedStringPsycheData(Pawn pawn, bool preserveMemory = false)
```

This functions returns the serialized `PsycheData`. The serialization uses delimiter `|`, `:`, `=`, `,`, `;`.

The serialized data can be deserialized into `PsycheData` using `DeserializeStringPsycheData`, or injected to pawns directly using `InjectSerializedStringPsycheData`.

```cs
public static PsycheData DeserializeStringPsycheData(string dataString)
```

```cs
public static PsycheData InjectSerializedStringPsycheData(Pawn pawn, string dataString, bool preserveMemory, bool randomizeSexualityIfUndefined)
```



