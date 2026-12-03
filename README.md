# `bevy_animation2`

An ECS-native animation crate for [Bevy Engine](https://bevy.org) built with `#![forbid(unsafe_code)]`.

## Highlights

- **ECS Tree Blend Graphs**: Blend nodes (`AnimationClipNode`, `BlendNode`, `AdditiveBlendNode`, `SubtractiveBlendNode`) are ordinary entities linked by a strict tree `BlendChildOf` / `BlendChildren` relationship with unified `AnimationWeight` components.
- **Native Target Relationships**: `AnimatedBy` / `AnimatedTargets` relationships with cached `TargetBindingIndex` lookups and a zero-boilerplate self-target shortcut (`AnimationTargetId::SELF`).
- **Typed Parallel Evaluation**: Per-component `register_animated_component::<C>()` systems eliminate `EntityMutExcept` and `.ambiguous_with_all()`.
- **Opt-In `AnimationPose<C>`**: Direct `&mut C` fast path by default, with an opt-in `AnimationPose<C>` staged buffer for modifiers that need pre-commit snapshots.
- **Native `EntityEvent`s**: `AnimationEvent<E>` plus lifecycle events (`AnimationStarted`, `AnimationLooped`, `AnimationFinishedEvent`) with no proc-macro crate and no `unsafe` code.
- **Per-Blend-Node Transitions**: `PlayTransition` observer + `TransitionState` / `FadeOut` components with `EaseFunction` support, allowing independent concurrent transitions on separate layers.
- **Composable Masks & Property Filters**: Non-inverted, unlimited `AnimationMask` + `AnimationMaskGroups` (with `HierarchyPropagatePlugin`) + `PropertyFilter`.
- **5-Stage Pipeline**: `CompileGraphs -> GraphControl -> AdvanceTime -> SampleAndMix -> PostProcessPose -> CommitAndEvents`, supporting `PostUpdate`, `FixedPostUpdate`, and `Manual` schedules.
- **Godot-Ready Architectural Seams**: Deterministic blending toward `RestPose<C>`, non-commutative `SubtractiveBlendNode` (`Sub2`), clip markers, `LoopMode::PingPong`, section playback, `DiscreteCurve`, and `AnimationLibrary`.

## Running Examples

```bash
cargo run --example animated_transform
cargo run --example animation_events
cargo run --example animated_ui
cargo run --example blend_graph
cargo run --example animation_masks
cargo run --example animated_mesh_events
cargo run --example morph_targets
```

## Running Tests

```bash
cargo test --all-features
cargo test --no-default-features
```

## License

Dual-licensed under either [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Bundled example assets (`assets/models/animated/Fox.glb`, `assets/models/animated/MorphStressTest.gltf`, `assets/fonts/FiraSans-Bold.ttf`) are sourced from Bevy's examples; see `assets/fonts/OFL.txt` for Fira Sans licensing.
