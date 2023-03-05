# Documentation
`public struct ActorModifier`
???

## Properties

#### `public bool IsActive`
???

#### `public static `[`ActorModifier`](https://github.com/Millipede406/PatchQuestModdingWiki/wiki/PatchQuest.ActorModifier)` Neutral`
???


#### ``
## Constructors

#### `static ActorModifier()`
???
# Code

```cs
using System;
using System.Runtime.InteropServices;
using Il2CppSystem;
using UnhollowerBaseLib;
using UnhollowerBaseLib.Attributes;

namespace PatchQuest
{
	// Token: 0x020001C6 RID: 454
	[StructLayout(LayoutKind.Explicit)]
	public struct ActorModifier
	{
		// Token: 0x0600236D RID: 9069 RVA: 0x000968A0 File Offset: 0x00094AA0
		[CallerCount(8)]
		[CachedScanResults(RefRangeStart = 65752, RefRangeEnd = 65760, XrefRangeStart = 65748, XrefRangeEnd = 65752, MetadataInitTokenRva = 31284432L, MetadataInitFlagRva = 34803244L)]
		public unsafe ActorModifier(ActorModifierMode mode, [Optional] float tween)
		{
			System.IntPtr* ptr = stackalloc System.IntPtr[checked(unchecked((System.UIntPtr)2) * (System.UIntPtr)sizeof(System.IntPtr))];
			*ptr = ref mode;
			ptr[checked(unchecked((System.UIntPtr)1) * (System.UIntPtr)sizeof(System.IntPtr)) / (System.UIntPtr)sizeof(System.IntPtr)] = ref tween;
			System.IntPtr returnedException;
			System.IntPtr intPtr = IL2CPP.il2cpp_runtime_invoke(ActorModifier.NativeMethodInfoPtr__ctor_Public_Void_ActorModifierMode_Single_0, ref this, (void**)ptr, ref returnedException);
			Il2CppException.RaiseExceptionIfNecessary(returnedException);
		}

		// Token: 0x17000F39 RID: 3897
		// (get) Token: 0x0600236E RID: 9070 RVA: 0x000968F8 File Offset: 0x00094AF8
		public unsafe bool IsActive
		{
			[CallerCount(3)]
			[CachedScanResults(RefRangeStart = 65760, RefRangeEnd = 65763, XrefRangeStart = 65760, XrefRangeEnd = 65760, MetadataInitTokenRva = 0L, MetadataInitFlagRva = 0L)]
			get
			{
				System.IntPtr* param = null;
				System.IntPtr returnedException;
				System.IntPtr obj = IL2CPP.il2cpp_runtime_invoke(ActorModifier.NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0, ref this, (void**)param, ref returnedException);
				Il2CppException.RaiseExceptionIfNecessary(returnedException);
				return *IL2CPP.il2cpp_object_unbox(obj);
			}
		}

		// Token: 0x0600236F RID: 9071 RVA: 0x0009693C File Offset: 0x00094B3C
		// Note: this type is marked as 'beforefieldinit'.
		static ActorModifier()
		{
			Il2CppClassPointerStore<ActorModifier>.NativeClassPtr = IL2CPP.GetIl2CppClass("Assembly-CSharp.dll", "PatchQuest", "ActorModifier");
			IL2CPP.il2cpp_runtime_class_init(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr);
			ActorModifier.NativeFieldInfoPtr_Neutral = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, "Neutral");
			ActorModifier.NativeFieldInfoPtr_Mode = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, "Mode");
			ActorModifier.NativeFieldInfoPtr_Tween = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, "Tween");
			ActorModifier.NativeFieldInfoPtr_Scaling = IL2CPP.GetIl2CppField(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, "Scaling");
			ActorModifier.NativeMethodInfoPtr__ctor_Public_Void_ActorModifierMode_Single_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, 100666536);
			ActorModifier.NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0 = IL2CPP.GetIl2CppMethodByToken(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, 100666537);
		}

		// Token: 0x06002370 RID: 9072 RVA: 0x000969E4 File Offset: 0x00094BE4
		public Il2CppSystem.Object BoxIl2CppObject()
		{
			return new Il2CppSystem.Object(IL2CPP.il2cpp_value_box(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr, ref this));
		}

		// Token: 0x17000F37 RID: 3895
		// (get) Token: 0x06002371 RID: 9073 RVA: 0x000969F6 File Offset: 0x00094BF6
		[System.Obsolete("Use Il2CppType.Of<T>() instead. This will be removed in a future version of unhollower.")]
		public static Il2CppSystem.Type Il2CppType
		{
			get
			{
				return Il2CppSystem.Type.internal_from_handle(IL2CPP.il2cpp_class_get_type(Il2CppClassPointerStore<ActorModifier>.NativeClassPtr));
			}
		}

		// Token: 0x17000F38 RID: 3896
		// (get) Token: 0x06002372 RID: 9074 RVA: 0x00096A08 File Offset: 0x00094C08
		// (set) Token: 0x06002373 RID: 9075 RVA: 0x00096A26 File Offset: 0x00094C26
		public unsafe static ActorModifier Neutral
		{
			get
			{
				ActorModifier result;
				IL2CPP.il2cpp_field_static_get_value(ActorModifier.NativeFieldInfoPtr_Neutral, (void*)(&result));
				return result;
			}
			set
			{
				IL2CPP.il2cpp_field_static_set_value(ActorModifier.NativeFieldInfoPtr_Neutral, (void*)(&value));
			}
		}

		// Token: 0x0400173B RID: 5947
		private static readonly System.IntPtr NativeFieldInfoPtr_Neutral;

		// Token: 0x0400173C RID: 5948
		private static readonly System.IntPtr NativeFieldInfoPtr_Mode;

		// Token: 0x0400173D RID: 5949
		private static readonly System.IntPtr NativeFieldInfoPtr_Tween;

		// Token: 0x0400173E RID: 5950
		private static readonly System.IntPtr NativeFieldInfoPtr_Scaling;

		// Token: 0x0400173F RID: 5951
		private static readonly System.IntPtr NativeMethodInfoPtr__ctor_Public_Void_ActorModifierMode_Single_0;

		// Token: 0x04001740 RID: 5952
		private static readonly System.IntPtr NativeMethodInfoPtr_get_IsActive_Public_get_Boolean_0;

		// Token: 0x04001741 RID: 5953
		[FieldOffset(0)]
		public readonly ActorModifierMode Mode;

		// Token: 0x04001742 RID: 5954
		[FieldOffset(4)]
		public readonly float Tween;

		// Token: 0x04001743 RID: 5955
		[FieldOffset(8)]
		public readonly float Scaling;
	}
}

```