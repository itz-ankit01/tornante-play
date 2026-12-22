# Roadside kit asset licences

Every texture under `public/assets/dressing/` comes from the CC0 sources below. Each source file was downloaded
once by `scripts/dressing/fetch-textures.mjs` (generic User-Agent), then packed and re-encoded for serving. The
foliage atlas and its normal twin are our own composition of the ambientCG leaf and grass scans
(`scripts/dressing/bake-foliage-atlas.mjs`). The fallen branches are the Poly Haven scan, decimated in Blender and
baked into `src/dressing/elements/branch-data.ts` (`scripts/dressing/bake-branches.mjs`).
CC0 1.0 Universal (public domain dedication): no attribution is required; it is recorded here for provenance.

- Poly Haven licence: https://polyhaven.com/license (CC0 1.0)
- ambientCG licence: https://docs.ambientcg.com/license/ (CC0 1.0)

Sign faces, reflectors, galvanised steel, grime and wear are procedural (drawn or computed by `src/dressing`), with
no third-party artwork.

## Assets

| Asset | Source | Page | Used for | Licence |
|---|---|---|---|---|
| broken_wall | Poly Haven | https://polyhaven.com/a/broken_wall | dry-stone walls | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://polyhaven.com/a/castle_wall_slates | mortared retaining walls | CC0 1.0 |
| cliff_side | Poly Haven | https://polyhaven.com/a/cliff_side | rock faces: bedded close-up detail; fallen stones, tunnel rock, wall copings | CC0 1.0 |
| dirty_concrete | Poly Haven | https://polyhaven.com/a/dirty_concrete | kerbs, gullies, footings, viaduct deck | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://polyhaven.com/a/dry_branches_medium_01 | fallen branches on the verge (geometry decimated and baked into src/dressing/elements/branch-data.ts) | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://polyhaven.com/a/dry_decay_leaves | heaps of fallen leaves against kerbs, rails and walls | CC0 1.0 |
| Foliage001 | ambientCG | https://ambientcg.com/view?id=Foliage001 | grass blades (composed into atlas/foliage_*.webp) | CC0 1.0 |
| Foliage002 | ambientCG | https://ambientcg.com/view?id=Foliage002 | dry grass seed heads (composed into atlas/foliage_*.webp) | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://polyhaven.com/a/gravel_floor_02 | gravel shoulder strips | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://polyhaven.com/a/large_sandstone_blocks_01 | viaduct, tunnel portal | CC0 1.0 |
| LeafSet011 | ambientCG | https://ambientcg.com/view?id=LeafSet011 | dry beech-like leaves (composed into atlas/foliage_*.webp) | CC0 1.0 |
| LeafSet017 | ambientCG | https://ambientcg.com/view?id=LeafSet017 | ivy leaves (composed into atlas/foliage_*.webp) | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://polyhaven.com/a/marble_cliff_03 | rock faces: the large-scale fracture pattern of a cliff | CC0 1.0 |
| rocky_trail | Poly Haven | https://polyhaven.com/a/rocky_trail | scree and soil at the foot and the brow of rock faces | CC0 1.0 |

## Source files (as downloaded)

md5 is of the downloaded file. Poly Haven files were verified against the md5 published by its API.

| Asset | Source | URL | md5 | Bytes | Licence |
|---|---|---|---|---|---|
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/broken_wall/broken_wall_arm_1k.jpg | `af2c2c3d5ecf2b1bdf170c1f60c9e4db` | 196416 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/broken_wall/broken_wall_diff_1k.jpg | `1f22e636417695104ef214631b1f94f9` | 650170 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/broken_wall/broken_wall_disp_1k.jpg | `f11e355be0599c842c3f13f0e286abb0` | 164983 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/broken_wall/broken_wall_nor_gl_1k.jpg | `cf5a334577dc94a2405a0ec9373c9b50` | 1045384 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/broken_wall/broken_wall_arm_2k.jpg | `2e155b096e3f67b2d675c5656f8047a3` | 700760 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/broken_wall/broken_wall_diff_2k.jpg | `7ff0ed5c404d7a0a1b36600eb0827fab` | 2382913 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/broken_wall/broken_wall_disp_2k.jpg | `eb7902338445a8b3196c7bf07cd28700` | 452744 | CC0 1.0 |
| broken_wall | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/broken_wall/broken_wall_nor_gl_2k.jpg | `18c57959df07a43c10371417d95ef174` | 3578159 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/castle_wall_slates/castle_wall_slates_arm_1k.jpg | `64f46720879286eb74fa194210910640` | 298965 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/castle_wall_slates/castle_wall_slates_diff_1k.jpg | `0f32f47b63c6303ba0d2c79d6672a402` | 625282 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/castle_wall_slates/castle_wall_slates_disp_1k.jpg | `d1c120e24040b619474d88a41be6db52` | 198898 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/castle_wall_slates/castle_wall_slates_nor_gl_1k.jpg | `e2909f4123b3dce0a4774de14e5f8685` | 1072473 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/castle_wall_slates/castle_wall_slates_arm_2k.jpg | `0109e42dafa4e1675ac13e87e86e0466` | 1149678 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/castle_wall_slates/castle_wall_slates_diff_2k.jpg | `abec73c50e2f2052d9c92f7ac10b8dbd` | 2381426 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/castle_wall_slates/castle_wall_slates_disp_2k.jpg | `adcaefa9d54b27ba5940351b3ec7602e` | 568574 | CC0 1.0 |
| castle_wall_slates | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/castle_wall_slates/castle_wall_slates_nor_gl_2k.jpg | `2d0f79ec91411413d25b03cd81db8e6a` | 4054865 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/cliff_side/cliff_side_arm_1k.jpg | `acfd75dad2fcf906652d6209cd6c4af1` | 551350 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/cliff_side/cliff_side_diff_1k.jpg | `a64986e5f858e4f8df30f0394ededd78` | 859756 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/cliff_side/cliff_side_disp_1k.jpg | `c80689a88e38487c36cc92f21b2e1604` | 210785 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/cliff_side/cliff_side_nor_gl_1k.jpg | `604fd4101fe5ad92181c22b96ed795c5` | 1007837 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/cliff_side/cliff_side_arm_2k.jpg | `124bf28fe0bb3733901c7d4bfcf7a13d` | 2130381 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/cliff_side/cliff_side_diff_2k.jpg | `6d129836144e271b30071281241e237d` | 3387348 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/cliff_side/cliff_side_disp_2k.jpg | `0cff18e450837d68f545e011aa8a84fa` | 628945 | CC0 1.0 |
| cliff_side | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/cliff_side/cliff_side_nor_gl_2k.jpg | `8209033c3ad15185977d91c92cf5866f` | 3585856 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dirty_concrete/dirty_concrete_arm_1k.jpg | `c0760744b70851195aa3f44c5b65d806` | 112953 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dirty_concrete/dirty_concrete_diff_1k.jpg | `c6a8dc8bd2aa5f81e7038561f7e602a8` | 666452 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dirty_concrete/dirty_concrete_disp_1k.jpg | `54915bcd37fa76c140da97b34986df14` | 251781 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dirty_concrete/dirty_concrete_nor_gl_1k.jpg | `bf8286fc94f90dbc117efafe5bb381c0` | 350169 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dirty_concrete/dirty_concrete_arm_2k.jpg | `59c1a6bcafa290717f8ddb942a7e9d3e` | 526449 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dirty_concrete/dirty_concrete_diff_2k.jpg | `935b487b6c68388fdbb705f37682cb24` | 2952697 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dirty_concrete/dirty_concrete_disp_2k.jpg | `20bb55fa68547519f8acef8d5b9a1908` | 812520 | CC0 1.0 |
| dirty_concrete | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dirty_concrete/dirty_concrete_nor_gl_2k.jpg | `7ae7d791c6750752441ec50e8ec38189` | 1507149 | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Models/gltf/1k/dry_branches_medium_01/dry_branches_medium_01_1k.gltf | `bd6d60dff97c59a80d770f94f23b566b` | 5844 | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Models/gltf/8k/dry_branches_medium_01/dry_branches_medium_01.bin | `10de852c8bf38e3f3ca5fb1d6c8de9d0` | 465172 | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Models/jpg/1k/dry_branches_medium_01/dry_branches_medium_01_arm_1k.jpg | `a0c5fface8ffdf81a806fcd5cf05788f` | 831180 | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Models/jpg/1k/dry_branches_medium_01/dry_branches_medium_01_diff_1k.jpg | `2b01d9d1613c88496250f64828566f7c` | 778799 | CC0 1.0 |
| dry_branches_medium_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Models/jpg/1k/dry_branches_medium_01/dry_branches_medium_01_nor_gl_1k.jpg | `d374fbbd8c4829310104cce0de7cd826` | 1170647 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dry_decay_leaves/dry_decay_leaves_arm_1k.jpg | `4e0a60db843c06278bcf7d1cbd26325e` | 841918 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dry_decay_leaves/dry_decay_leaves_diff_1k.jpg | `195514abaeb19e6766df1c8ba181f29c` | 756437 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dry_decay_leaves/dry_decay_leaves_disp_1k.jpg | `64ad99b850ae5ee2af06f98ec2721dc8` | 415515 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/dry_decay_leaves/dry_decay_leaves_nor_gl_1k.jpg | `7fe6c1aee86a022636323b017968a8ec` | 1072874 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dry_decay_leaves/dry_decay_leaves_arm_2k.jpg | `3535b41dd9d24295d680e2c047beba3e` | 2918224 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dry_decay_leaves/dry_decay_leaves_diff_2k.jpg | `922abbf4d0910b1557e13695306c3f7d` | 2856071 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dry_decay_leaves/dry_decay_leaves_disp_2k.jpg | `f60637cb8d8b4941aece306b5fc45c9c` | 1191385 | CC0 1.0 |
| dry_decay_leaves | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/dry_decay_leaves/dry_decay_leaves_nor_gl_2k.jpg | `d738a242d0b12ba5da47d705622b585b` | 3920921 | CC0 1.0 |
| Foliage001 | ambientCG | https://ambientcg.com/get?file=Foliage001_2K-JPG.zip | `7101a6c7df6565ba8babbd890eec57cf` | 12221503 | CC0 1.0 |
| Foliage002 | ambientCG | https://ambientcg.com/get?file=Foliage002_2K-JPG.zip | `00e5909326e765872da397cf3cc73c91` | 9235597 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/gravel_floor_02/gravel_floor_02_arm_1k.jpg | `985dce4fb099a723dc083286d2ed757a` | 1103127 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/gravel_floor_02/gravel_floor_02_diff_1k.jpg | `9e420814367b8ee7a25bcfea10ff4b08` | 1240441 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/gravel_floor_02/gravel_floor_02_disp_1k.jpg | `1ba47d543943b4d855d169603f4c579e` | 682480 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/gravel_floor_02/gravel_floor_02_nor_gl_1k.jpg | `ed3da750848a3e05faff98bc5b08c491` | 1545680 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/gravel_floor_02/gravel_floor_02_arm_2k.jpg | `864559719eba2c5784390aae97f88233` | 4204438 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/gravel_floor_02/gravel_floor_02_diff_2k.jpg | `db7865191e53523b2b9eabc85a7f73c3` | 4698557 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/gravel_floor_02/gravel_floor_02_disp_2k.jpg | `3b1b0ad87e97f3723c48d1229eb81870` | 2160182 | CC0 1.0 |
| gravel_floor_02 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/gravel_floor_02/gravel_floor_02_nor_gl_2k.jpg | `6d1c9823f61e798fe15388e99668be7a` | 5894173 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/large_sandstone_blocks_01/large_sandstone_blocks_01_arm_1k.jpg | `d48e940353414dc6a0c70dedc1141265` | 195142 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/large_sandstone_blocks_01/large_sandstone_blocks_01_diff_1k.jpg | `78dd6175efd141c63bf19cc40f97cb9a` | 611293 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/large_sandstone_blocks_01/large_sandstone_blocks_01_disp_1k.jpg | `a6e687b066c10cdacf534891e1760fd1` | 157380 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/large_sandstone_blocks_01/large_sandstone_blocks_01_nor_gl_1k.jpg | `cb9717ae6a54990c0bc57b1e10f674a8` | 949976 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/large_sandstone_blocks_01/large_sandstone_blocks_01_arm_2k.jpg | `34464aa48eba3b72767b05c6a3f9ffed` | 770109 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/large_sandstone_blocks_01/large_sandstone_blocks_01_diff_2k.jpg | `5bdfbfa1dad71d6b7cfead899e28f801` | 2417935 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/large_sandstone_blocks_01/large_sandstone_blocks_01_disp_2k.jpg | `6e9385a9dedf10dcd09f4218563458d1` | 463965 | CC0 1.0 |
| large_sandstone_blocks_01 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/large_sandstone_blocks_01/large_sandstone_blocks_01_nor_gl_2k.jpg | `82ff585bf87de456cd7588773a765a81` | 3819684 | CC0 1.0 |
| LeafSet011 | ambientCG | https://ambientcg.com/get?file=LeafSet011_2K-JPG.zip | `d46eb94b883d01bc14ea25ab937d9109` | 14859220 | CC0 1.0 |
| LeafSet017 | ambientCG | https://ambientcg.com/get?file=LeafSet017_2K-JPG.zip | `246bf7cb89b70b6e56cf24b2d4daa38b` | 11557785 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/marble_cliff_03/marble_cliff_03_arm_1k.jpg | `26ab82420e2e403d6bd738bfb65d3d59` | 651595 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/marble_cliff_03/marble_cliff_03_diff_1k.jpg | `b9ed9b691903facfabace192214cc764` | 894342 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/marble_cliff_03/marble_cliff_03_disp_1k.jpg | `4003b4ff0bb467b3bb105d592bff14f8` | 209107 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/marble_cliff_03/marble_cliff_03_nor_gl_1k.jpg | `1d253eb8a24972c81886de61ad95143e` | 939836 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/marble_cliff_03/marble_cliff_03_arm_2k.jpg | `4d4d29385e4c9e28dacfa93aa0eed227` | 2129659 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/marble_cliff_03/marble_cliff_03_diff_2k.jpg | `3cbe8619112065b98260c3507e77bf28` | 3068300 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/marble_cliff_03/marble_cliff_03_disp_2k.jpg | `d4a6410d30b90db6f0a5f0b894131398` | 619361 | CC0 1.0 |
| marble_cliff_03 | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/marble_cliff_03/marble_cliff_03_nor_gl_2k.jpg | `e991fc38fdc039cf646da0846c781162` | 2771168 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/rocky_trail/rocky_trail_arm_1k.jpg | `fb9fdd5a66762bfc2c0c82ccb8d34088` | 1085984 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/rocky_trail/rocky_trail_diff_1k.jpg | `f515d1f026fe4a022d5c182f191d60dc` | 1076180 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/rocky_trail/rocky_trail_disp_1k.jpg | `9eda48b670ca4997d9c8694010929b96` | 418491 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/rocky_trail/rocky_trail_nor_gl_1k.jpg | `72db2dba30e2c1685c2c203508528a29` | 1398291 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/rocky_trail/rocky_trail_arm_2k.jpg | `97daa9ca7cc355d7fe3389a1b555a407` | 3986946 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/rocky_trail/rocky_trail_diff_2k.jpg | `7327bf7d48d33688fb12465222ee3f22` | 4208713 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/rocky_trail/rocky_trail_disp_2k.jpg | `a284765925e99896b088b791e4b1b0ad` | 1244065 | CC0 1.0 |
| rocky_trail | Poly Haven | https://dl.polyhaven.org/file/ph-assets/Textures/jpg/2k/rocky_trail/rocky_trail_nor_gl_2k.jpg | `4642b3c833d526b23c96baa84f5bf429` | 5525906 | CC0 1.0 |
