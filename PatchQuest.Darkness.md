# Documentation
A static class that controls the darkness/fog effect seen in areas like the Bat Shrine.

## Properties

### `public static bool ALWAYS_DARK`
???

### `public static `[`DarknessSettings`](https://nopage)` targetSettings`
???

### `public static float TweenSpeed`
???

### `public static float Intensity`
Controls the intensity of the darkness effect. Setting this to 0 makes the darkness invisible.

### `public static float Distortion`
???

### `public static Color Color`
???

### `public static float Alpha`
???

### `public static float LightScaling`
???

### `public static `[`DarknessEffect`](https://nopage)` effect`
???

## Methods

### `public static void Update()`
???

## Constructors

### `static Darkness()`
???

### `public Darkness(System.IntPtr P_0)`
???

# Code
```cs
using Il2CppSystem;
using System;
using UnhollowerBaseLib;
using UnhollowerBaseLib.Attributes;
using UnityEngine;

namespace PatchQuest
{
    public static class Darkness : Il2CppSystem.Object
    {
        private static readonly System.IntPtr NativeFieldInfoPtr_ALWAYS_DARK;
        private static readonly System.IntPtr NativeFieldInfoPtr_targetSettings;
        private static readonly System.IntPtr NativeFieldInfoPtr_TweenSpeed;
        private static readonly System.IntPtr NativeFieldInfoPtr_Intensity;
        private static readonly System.IntPtr NativeFieldInfoPtr_Distortion;
        private static readonly System.IntPtr NativeFieldInfoPtr_Color;
        private static readonly System.IntPtr NativeFieldInfoPtr_Alpha;
        private static readonly System.IntPtr NativeFieldInfoPtr_LightScaling;
        private static readonly System.IntPtr NativeFieldInfoPtr_effect;
        private static readonly System.IntPtr NativeMethodInfoPtr_Update_Public_Static_Void_0;

        [System.Obsolete("Use Il2CppType.Of<T>() instead. This will be removed in a future version of unhollower.")]
        public new static Il2CppSystem.Type Il2CppType => Il2CppSystem.Type.internal_from_handle(IL2CPP.il2cpp_class_get_type(Il2CppClassPointerStore<Darkness>.NativeClassPtr));

        public unsafe static bool ALWAYS_DARK
        {
            get
            {
                bool result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_ALWAYS_DARK, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_ALWAYS_DARK, &value);
            }
        }

        public unsafe static DarknessSettings targetSettings
        {
            get
            {
                DarknessSettings result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_targetSettings, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_targetSettings, &value);
            }
        }

        public unsafe static float TweenSpeed
        {
            get
            {
                float result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_TweenSpeed, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_TweenSpeed, &value);
            }
        }

        public unsafe static float Intensity
        {
            get
            {
                float result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_Intensity, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_Intensity, &value);
            }
        }

        public unsafe static float Distortion
        {
            get
            {
                float result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_Distortion, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_Distortion, &value);
            }
        }

        public unsafe static Color Color
        {
            get
            {
                Color result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_Color, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_Color, &value);
            }
        }

        public unsafe static float Alpha
        {
            get
            {
                float result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_Alpha, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_Alpha, &value);
            }
        }

        public unsafe static float LightScaling
        {
            get
            {
                float result;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_LightScaling, &result);
                return result;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_LightScaling, &value);
            }
        }

        public unsafe static DarknessEffect effect
        {
            get
            {
                System.IntPtr intPtr;
                IL2CPP.il2cpp_field_static_get_value(NativeFieldInfoPtr_effect, &intPtr);
                System.IntPtr intPtr2 = intPtr;
                return (intPtr2 != (System.IntPtr)0) ? new DarknessEffect(intPtr2) : null;
            }
            set
            {
                IL2CPP.il2cpp_field_static_set_value(NativeFieldInfoPtr_effect, (void*)(nint)IL2CPP.Il2CppObjectBaseToPtr(value));
            }
        }

        [CallerCount(1)]
        [CachedScanResults(RefRangeStart = 157921, RefRangeEnd = 157922, XrefRangeStart = 157845, XrefRangeEnd = 157921, MetadataInitTokenRva = 30778588L, MetadataInitFlagRva = 34784043L)]
        public unsafe static void Update()
        {
            System.IntPtr* param = null;
            System.IntPtr exc;
            System.IntPtr intPtr = IL2CPP.il2cpp_runtime_invoke(NativeMethodInfoPtr_Update_Public_Static_Void_0, (System.IntPtr)0, (void**)param, ref exc);
            Il2CppException.RaiseExceptionIfNecessary(exc);
        }

        static Darkness()
        {
            Il2CppClassPointerStore<Darkness>.NativeClassPtr = IL2CPP.GetIl2CppClass("Assembly-CSharp.dll", "PatchQuest", "Darkness");
            NativeFieldInfoPtr_ALWAYS_DARK = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "ALWAYS_DARK");
            NativeFieldInfoPtr_targetSettings = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "targetSettings");
            NativeFieldInfoPtr_TweenSpeed = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "TweenSpeed");
            NativeFieldInfoPtr_Intensity = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "Intensity");
            NativeFieldInfoPtr_Distortion = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "Distortion");
            NativeFieldInfoPtr_Color = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "Color");
            NativeFieldInfoPtr_Alpha = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "Alpha");
            NativeFieldInfoPtr_LightScaling = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "LightScaling");
            NativeFieldInfoPtr_effect = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<Darkness>.NativeClassPtr, "effect");
            NativeMethodInfoPtr_Update_Public_Static_Void_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<Darkness>.NativeClassPtr, 100675072);
        }

        public Darkness(System.IntPtr P_0)
            : base(P_0)
        {
        }
    }
}

```