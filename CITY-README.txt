WRECKBOUND — Wreckhaven City Assets
Upload all extracted files directly to the root of your existing playground-wreckbound repository, main branch. The city-manifest.json is separate from the existing manifest.json; do not replace the original quarry manifest.
Expected URL: https://raw.githubusercontent.com/reymarkcunanan/playground-wreckbound/main/city-manifest.json
All GLBs are standalone, with their original Kenney texture atlases embedded. No additional downloads are required for their materials.
Road tiles have original 1x1 unit footprints (including intersections, bends and pavement); apply ONE uniform world scale (suggested 9m tile) and grid snap; do not individually normalize their height. Verify road orientation and lane joins before generating the map.
Suggested building heights and vehicle lengths are gameplay starting targets, not source measurements; preserve aspect ratios. Vehicle wheel node names are recorded where available, so animate existing parts if practical.
Buildings are intact visual shells, NOT pre-fractured models. Use modular procedural support sections and generic matched rubble for collapse. Road visual tiles must follow actual deformable terrain; remove or split affected tiles when underlying asphalt is excavated.
Pedestrian models are not part of the supplied packs. Use simple stylized procedural noncombat pedestrians, or source a compatible separate pack later.
Source licenses from all four Kenney packs are included (CC0).
