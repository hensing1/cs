## PICA
[[PICA.pdf]]
*Physics-Integrated Clothed Avatar*, 2024

Input: multi-view Videos
Output: 2 separate 3DGS-Modelle, 1 für Körper und 1 für Klamotten

Graph Neural Network (GNN) für Physiksimulation

### References
- GNN
	- Grigorev et al. – HOOD: Hierarchical graphs for generalized modelling of clothing dynamics, 2023
- 3DGS-based Human Avatars
	- Waczyńska et al. – GaMeS: Mesh-based adapting and modification of Gaussian Splatting, 2024
	- Xie et al. – PhysGaussian: Physics-integrated 3D Gaussians for generative dynamics, 2023


## MPMAvatar
[[MPMAvatar.pdf]]
*Learning 3D Gaussian Avatars with Accurate and Robust Physics-Based Dynamics*, 2025

Input: multi-view Videos
Output: animierbarer Avatar (z.B. SMPL-X Parameter) mit physikalisch simulierter Kleidung und Objektinteraktion

MPM: Material Point Method, Jiang et al. 2016


## SMAGA
[[SMAGA.pdf]]
*Secondary Motion-Aware 3D Clothed Gaussian Avatars from Monocular Videos*, ICLR 2026

Input: einzelnes, monokulares Video
Output: animierbarer Avatar (all-in-one, keine nackten Templates), mit Fokus auf sekundäre Bewegungen (lose Kleidung)

- addresses "struggles with dynamic appearances" in 3DGS
- dynamic appearance for loose clothing
- body-template
- gaussians in graph
- single-view
- evaluation dataset

Primary Motions: movements of body parts
Secondary Motions: cloth dynamics

"3DGS-based avatar methods":
- Lei et al 2024: GART
- Hu et al. 2024: GaussianAvatar
- Moon et al. 2024: Expressive whole-body 3D Gaussian Avatar
- Qian et al. 2024: GaussianAvatars

-> rely on "parametric template models" (naked body shape)

Contribution:
- template-free initialization
	- no naked-body templates
- Bewegungen vorhersagen durch Bewegungsgraph und finite Elemente
- benötigt nur monokulare Videos


## DAMA
[[DAMA.pdf]]
*Disentangled Body-Anchored Gaussians for Controllable Multi-Layered Avatars*, 2026

Input: multi-view, masked RGB Images
Output: nacktes Körpermodell + überlagernde Klamotten, die gemeinsam physikalisch animiert werden können
