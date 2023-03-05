# Documentation

```cs
public struct DarknessSettings
```

## Properties

### public bool IsActive
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Light
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Dark
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) SemiDark
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Mist
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Fog
???

### public Color Color
???

### public float Intensity
???

### public float Distortion
???

## Methods

### public [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) MoveTowards([DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) target, float lerp)
???

returns [`DarknessSettings`](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings): ???

### public bool Matches([DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) other)
???

returns `bool`: ???

## Constructors

### public [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings)(Color color, float intensity, float distortion)
Creates a new [`DarknessSettings`](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings), with a color of `color`, `intensity` intensity and `distortion` distortion.

`intensity` controls the intensity of the darkness effect, with 0 being completely invisible, `color` determining the color of the darkness effect, and `distortion` determining ???

#### overloads:

* static DarknessSettings()
* public DarknessSettings(float intensity)


# Code
```cs
The entire decompiled code, pasted from dnSpy
```