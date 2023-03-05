# Documentation

```cs
public struct DarknessSettings
```

## Properties

### public bool IsActive
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Light
Darkness settings for no darkness.

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Dark
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) SemiDark
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Mist
???

### public static [DarknessSettings](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings) Fog
Darkness settings in the following rooms:
* Bat Shrine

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
Creates a new [`DarknessSettings`](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings), with a [Color](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings#public-color-color) of `color`, `intensity` [Intensity](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings#public-float-intensity) and `distortion` [Distortion](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.DarknessSettings#public-float-distortion)


#### overloads:

* static DarknessSettings()
* public DarknessSettings(float intensity)


# Code
```cs
using System;
using System.Runtime.InteropServices;
using Il2CppSystem;
using UnhollowerBaseLib;
using UnhollowerBaseLib.Attributes;
using UnityEngine;

namespace PatchQuest
{
	// Token: 0x020005FA RID: 1530
	[StructLayout(LayoutKind.Explicit)]
	public struct DarknessSettings
	{
		// Token: 0x06007F94 RID: 32660 RVA: 0x002219F4 File Offset: 0x0021FBF4
		[CallerCount(48)]
		[CachedScanResults(RefRangeStart = 157749, RefRangeEnd = 157797, XrefRangeStart = 157744, XrefRangeEnd = 157749, MetadataInitTokenRva = 30778536L, MetadataInitFlagRva = 34784044L)]
		public unsafe DarknessSettings(Color color, float intensity, float distortion)
		{
			System.IntPtr* ptr = stackalloc System.IntPtr[checked(unchecked((System.UIntPtr)3) * (System.UIntPtr)sizeof(System.IntPtr))];
			*ptr = ref color;
			ptr[checked(unchecked((System.UIntPtr)1) * (System.UIntPtr)sizeof(System.IntPtr)) / (System.UIntPtr)sizeof(System.IntPtr)] = ref intensity;
			ptr[checked(unchecked((System.UIntPtr)2) * (System.UIntPtr)sizeof(System.IntPtr)) / (System.UIntPtr)sizeof(System.IntPtr)] = ref distortion;
			System.IntPtr returnedException;
			System.IntPtr intPtr = IL2CPP.il2cpp_runtime_invoke(DarknessSettings.NativeMethodInfoPtr__ctor_Public_Void_Color_Single_Single_0, ref this, (void**)ptr, ref returnedException);
			Il2CppException.RaiseExceptionIfNecessary(returnedException);
		}

		// Token: 0x06007F95 RID: 32661 RVA: 0x00221A60 File Offset: 0x0021FC60
		[CallerCount(29)]
		[CachedScanResults(RefRangeStart = 157802, RefRangeEnd = 157831, XrefRangeStart = 157797, XrefRangeEnd = 157802, MetadataInitTokenRva = 30778576L, MetadataInitFlagRva = 34784045L)]
		public unsafe DarknessSettings(float intensity)
		{
			System.IntPtr* ptr = stackalloc System.IntPtr[checked(unchecked((System.UIntPtr)1) * (System.UIntPtr)sizeof(System.IntPtr))];
			*ptr = ref intensity;
			System.IntPtr returnedException;
			System.IntPtr intPtr = IL2CPP.il2cpp_runtime_invoke(DarknessSettings.NativeMethodInfoPtr__ctor_Public_Void_Single_0, ref this, (void**)ptr, ref returnedException);
			Il2CppException.RaiseExceptionIfNecessary(returnedException);
		}

		// Token: 0x06007F96 RID: 32662 RVA: 0x00221AA8 File Offset: 0x0021FCA8
		[CallerCount(0)]
		[CachedScanResults(RefRangeStart = 0, RefRangeEnd = 0, XrefRangeStart = 157831, XrefRangeEnd = 157842, MetadataInitTokenRva = 30778488L, MetadataInitFlagRva = 34784046L)]
		public unsafe DarknessSettings MoveTowards(DarknessSettings target, float lerp)
		{
			System.IntPtr* ptr = stackalloc System.IntPtr[checked(unchecked((System.UIntPtr)2) * (System.UIntPtr)sizeof(System.IntPtr))];
			*ptr = ref target;
			ptr[checked(unchecked((System.UIntPtr)1) * (System.UIntPtr)sizeof(System.IntPtr)) / (System.UIntPtr)sizeof(System.IntPtr)] = ref lerp;
			System.IntPtr returnedException;
			System.IntPtr obj = IL2CPP.il2cpp_runtime_invoke(DarknessSettings.NativeMethodInfoPtr_MoveTowards_Public_DarknessSettings_DarknessSettings_Single_0, ref this, (void**)ptr, ref returnedException);
			Il2CppException.RaiseExceptionIfNecessary(returnedException);
			return *IL2CPP.il2cpp_object_unbox(obj);
		}

		// Token: 0x170035FB RID: 13819
		// (get) Token: 0x06007F97 RID: 32663 RVA: 0x00221B10 File Offset: 0x0021FD10
		public unsafe bool IsActive
		{
			[CallerCount(2)]
			[CachedScanResults(RefRangeStart = 157842, RefRangeEnd = 157844, XrefRangeStart = 157842, XrefRangeEnd = 157842, MetadataInitTokenRva = 0L, MetadataInitFlagRva = 0L)]
			get
			{
				System.IntPtr* param = null;
				System.IntPtr returnedException;
				System.IntPtr obj = IL2CPP.il2cpp_runtime_invoke(DarknessSettings.NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0, ref this, (void**)param, ref returnedException);
				Il2CppException.RaiseExceptionIfNecessary(returnedException);
				return *IL2CPP.il2cpp_object_unbox(obj);
			}
		}

		// Token: 0x06007F98 RID: 32664 RVA: 0x00221B54 File Offset: 0x0021FD54
		[CallerCount(0)]
		[CachedScanResults(RefRangeStart = 0, RefRangeEnd = 0, XrefRangeStart = 157844, XrefRangeEnd = 157845, MetadataInitTokenRva = 0L, MetadataInitFlagRva = 0L)]
		public unsafe bool Matches(DarknessSettings other)
		{
			System.IntPtr* ptr = stackalloc System.IntPtr[checked(unchecked((System.UIntPtr)1) * (System.UIntPtr)sizeof(System.IntPtr))];
			*ptr = ref other;
			System.IntPtr returnedException;
			System.IntPtr obj = IL2CPP.il2cpp_runtime_invoke(DarknessSettings.NativeMethodInfoPtr_Matches_Public_Boolean_DarknessSettings_0, ref this, (void**)ptr, ref returnedException);
			Il2CppException.RaiseExceptionIfNecessary(returnedException);
			return *IL2CPP.il2cpp_object_unbox(obj);
		}

		// Token: 0x06007F99 RID: 32665 RVA: 0x00221BA8 File Offset: 0x0021FDA8
		// Note: this type is marked as 'beforefieldinit'.
		static DarknessSettings()
		{
			Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr = IL2CPP.GetIl2CppClass("Assembly-CSharp.dll", "PatchQuest", "DarknessSettings");
			IL2CPP.il2cpp_runtime_class_init(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr);
			DarknessSettings.NativeFieldInfoPtr_Light = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Light");
			DarknessSettings.NativeFieldInfoPtr_Dark = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Dark");
			DarknessSettings.NativeFieldInfoPtr_SemiDark = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "SemiDark");
			DarknessSettings.NativeFieldInfoPtr_Mist = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Mist");
			DarknessSettings.NativeFieldInfoPtr_Fog = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Fog");
			DarknessSettings.NativeFieldInfoPtr_Color = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Color");
			DarknessSettings.NativeFieldInfoPtr_Intensity = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Intensity");
			DarknessSettings.NativeFieldInfoPtr_Distortion = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, "Distortion");
			DarknessSettings.NativeMethodInfoPtr__ctor_Public_Void_Color_Single_Single_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, 100675065);
			DarknessSettings.NativeMethodInfoPtr__ctor_Public_Void_Single_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, 100675066);
			DarknessSettings.NativeMethodInfoPtr_MoveTowards_Public_DarknessSettings_DarknessSettings_Single_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, 100675067);
			DarknessSettings.NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, 100675068);
			DarknessSettings.NativeMethodInfoPtr_Matches_Public_Boolean_DarknessSettings_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, 100675069);
		}

		// Token: 0x06007F9A RID: 32666 RVA: 0x00221CDC File Offset: 0x0021FEDC
		public Il2CppSystem.Object BoxIl2CppObject()
		{
			return new Il2CppSystem.Object(IL2CPP.il2cpp_value_box(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr, ref this));
		}

		// Token: 0x170035F5 RID: 13813
		// (get) Token: 0x06007F9B RID: 32667 RVA: 0x00221CEE File Offset: 0x0021FEEE
		[System.Obsolete("Use Il2CppType.Of<T>() instead. This will be removed in a future version of unhollower.")]
		public static Il2CppSystem.Type Il2CppType
		{
			get
			{
				return Il2CppSystem.Type.internal_from_handle(IL2CPP.il2cpp_class_get_type(Il2CppClassPointerStore<DarknessSettings>.NativeClassPtr));
			}
		}

		// Token: 0x170035F6 RID: 13814
		// (get) Token: 0x06007F9C RID: 32668 RVA: 0x00221D00 File Offset: 0x0021FF00
		// (set) Token: 0x06007F9D RID: 32669 RVA: 0x00221D1E File Offset: 0x0021FF1E
		public unsafe static DarknessSettings Light
		{
			get
			{
				DarknessSettings result;
				IL2CPP.il2cpp_field_static_get_value(DarknessSettings.NativeFieldInfoPtr_Light, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(DarknessSettings.NativeFieldInfoPtr_Light, (void*)(&value));
			}
		}

		// Token: 0x170035F7 RID: 13815
		// (get) Token: 0x06007F9E RID: 32670 RVA: 0x00221D30 File Offset: 0x0021FF30
		// (set) Token: 0x06007F9F RID: 32671 RVA: 0x00221D4E File Offset: 0x0021FF4E
		public unsafe static DarknessSettings Dark
		{
			get
			{
				DarknessSettings result;
				IL2CPP.il2cpp_field_static_get_value(DarknessSettings.NativeFieldInfoPtr_Dark, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(DarknessSettings.NativeFieldInfoPtr_Dark, (void*)(&value));
			}
		}

		// Token: 0x170035F8 RID: 13816
		// (get) Token: 0x06007FA0 RID: 32672 RVA: 0x00221D60 File Offset: 0x0021FF60
		// (set) Token: 0x06007FA1 RID: 32673 RVA: 0x00221D7E File Offset: 0x0021FF7E
		public unsafe static DarknessSettings SemiDark
		{
			get
			{
				DarknessSettings result;
				IL2CPP.il2cpp_field_static_get_value(DarknessSettings.NativeFieldInfoPtr_SemiDark, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(DarknessSettings.NativeFieldInfoPtr_SemiDark, (void*)(&value));
			}
		}

		// Token: 0x170035F9 RID: 13817
		// (get) Token: 0x06007FA2 RID: 32674 RVA: 0x00221D90 File Offset: 0x0021FF90
		// (set) Token: 0x06007FA3 RID: 32675 RVA: 0x00221DAE File Offset: 0x0021FFAE
		public unsafe static DarknessSettings Mist
		{
			get
			{
				DarknessSettings result;
				IL2CPP.il2cpp_field_static_get_value(DarknessSettings.NativeFieldInfoPtr_Mist, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(DarknessSettings.NativeFieldInfoPtr_Mist, (void*)(&value));
			}
		}

		// Token: 0x170035FA RID: 13818
		// (get) Token: 0x06007FA4 RID: 32676 RVA: 0x00221DC0 File Offset: 0x0021FFC0
		// (set) Token: 0x06007FA5 RID: 32677 RVA: 0x00221DDE File Offset: 0x0021FFDE
		public unsafe static DarknessSettings Fog
		{
			get
			{
				DarknessSettings result;
				IL2CPP.il2cpp_field_static_get_value(DarknessSettings.NativeFieldInfoPtr_Fog, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(DarknessSettings.NativeFieldInfoPtr_Fog, (void*)(&value));
			}
		}

		// Token: 0x04005633 RID: 22067
		private static readonly System.IntPtr NativeFieldInfoPtr_Light;

		// Token: 0x04005634 RID: 22068
		private static readonly System.IntPtr NativeFieldInfoPtr_Dark;

		// Token: 0x04005635 RID: 22069
		private static readonly System.IntPtr NativeFieldInfoPtr_SemiDark;

		// Token: 0x04005636 RID: 22070
		private static readonly System.IntPtr NativeFieldInfoPtr_Mist;

		// Token: 0x04005637 RID: 22071
		private static readonly System.IntPtr NativeFieldInfoPtr_Fog;

		// Token: 0x04005638 RID: 22072
		private static readonly System.IntPtr NativeFieldInfoPtr_Color;

		// Token: 0x04005639 RID: 22073
		private static readonly System.IntPtr NativeFieldInfoPtr_Intensity;

		// Token: 0x0400563A RID: 22074
		private static readonly System.IntPtr NativeFieldInfoPtr_Distortion;

		// Token: 0x0400563B RID: 22075
		private static readonly System.IntPtr NativeMethodInfoPtr__ctor_Public_Void_Color_Single_Single_0;

		// Token: 0x0400563C RID: 22076
		private static readonly System.IntPtr NativeMethodInfoPtr__ctor_Public_Void_Single_0;

		// Token: 0x0400563D RID: 22077
		private static readonly System.IntPtr NativeMethodInfoPtr_MoveTowards_Public_DarknessSettings_DarknessSettings_Single_0;

		// Token: 0x0400563E RID: 22078
		private static readonly System.IntPtr NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0;

		// Token: 0x0400563F RID: 22079
		private static readonly System.IntPtr NativeMethodInfoPtr_Matches_Public_Boolean_DarknessSettings_0;

		// Token: 0x04005640 RID: 22080
		[FieldOffset(0)]
		public Color Color;

		// Token: 0x04005641 RID: 22081
		[FieldOffset(16)]
		public float Intensity;

		// Token: 0x04005642 RID: 22082
		[FieldOffset(20)]
		public float Distortion;
	}
}

```