## [Trait Integration]

**Rimpsyche** adjusts pawns' psyche values based on their traits and genes dynamically, without saving any permanent changes.
This means you can add, adjust, or remove trait effects at any time, and these changes will immediately be applied to the psyche, even if the pawn was created before the update.

This documentation is for modders who wish to integrate their own traits to adjust pawns' psyche values.

### Resources

* A list of personality facets and nodes with descriptions can be found [here](https://docs.google.com/spreadsheets/d/1_-p5dK_3EAXu-g0_FUMbe6yIkB8BmALpyU0w5ZL3NYw/edit?usp=sharing).
* In the 'Trait' tab of the sheet, you can also see how vanilla traits modify personality nodes and facets.

## [Introduction]

### **Nodes**

Nodes are the actual values used to calculate a pawn's actions and reactions.
Adjusting a node value is like target shooting with a gun—it's precise and focused. Normally, you only want to adjust nodes with traits.
Nodes have a base range of -1 to 1. I usually use increments of 0.5, but it's not always the case.

### **Facets**

Facets are the building blocks that make up nodes. Different facets combine to form a node.
Changing a facet value is like dropping a bomb—it impacts multiple personality nodes, even if you adjust just one facet. You should only adjust facets when you want to influence the overall tone of a pawn’s personality.
Facets have a base range of -50 to 50. I generally use increments of 50, but this can vary.

## [Basic Info]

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

## [Scope Data]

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

## [Scope Patch]

You can patch and add the necessary data to the `<scopes>` section to make your trait affect personality nodes.
Below is an example patch from the **"Bad People"** mod. This operation adds the trait **BadPeople_Evil** as a scoping trait to **Rimpsyche_Compassion** with a range of -1 to 0:

```xml
<Operation Class="PatchOperationConditional">
  <xpath>*/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]/scopes</xpath>
  <match Class="PatchOperationAdd">
    <xpath>*/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]/scopes</xpath>
    <value>
      <li>
        <traitDefname>BadPeople_Evil</traitDefname>
        <centerOffset>-0.5</centerOffset>
        <range>0.5</range>
      </li>
    </value>
  </match>
  <nomatch Class="PatchOperationAdd">
    <xpath>*/Maux36.RimPsyche.PersonalityDef[defName = "Rimpsyche_Compassion"]</xpath>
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

## [Warnings]

Avoid having your scopes or gates "straddle" 0. Instead, keep the scope or gate entirely on the positive or negative side. This is important for the following reasons:

1. **Personality behavior** changes based on the node's sign. Straddling both positive and negative ranges can lead to inconsistent behavior.
2. When aggregating scopes and gates, Rimpsyche treats positive and negative **centerOffsets** separately, assuming their ranges are contained within one side.

## [Disposition Considerations]

If your trait also affects pawn stats, and if the personality it adjusts influences stats through the **Disposition** module, you should balance the trait's stat adjustments to ensure game balance.
For more information on balancing, check the **'Stats'** tab in the [Disposition documentation](disposition document).