WRECKBOUND - Phase 3 asset selection
Upload the CONTENTS of this wreckbound folder into wreckbound/ in your existing GitHub repository (main branch). Do not upload the ZIP alone.
Expected manifest URL: https://raw.githubusercontent.com/reymarkcunanan/playground-game-assets/main/wreckbound/manifest.json
All model files are standalone GLBs, with Kenney color maps embedded where needed. No reskinning or rigging was performed.
Suggested heights are gameplay targets in meters relative to an approximately 2 m robot; adjust to your existing scale. They are not source model dimensions.
Textures: supplied 1K Poly Haven ZIPs; JPEG albedo is original. EXR normal/roughness/metalness were converted to 8-bit PNG without a display color transform. Load albedo as sRGB; all data maps use NoColorSpace. OpenGL (+Y) normals. Avoid displacement on destructible terrain: visual displacement would mismatch collision geometry.
Kenney packs: see accompanying CC0 licenses. Texture provenance: supplied Poly Haven archives; original archives contain no separate license text. See https://polyhaven.com/license.
GLBs are not pre-fractured. Use original meshes intact, then material-matched generic debris, or explicitly modular structural assemblies for physical collapse.
