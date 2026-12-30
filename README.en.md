[**Ler em português**](https://github.com/MarcelloPortelaX)

<a href="https://demeterkit.vercel.app/"><img src="assets/caderno.webp" width="100%" alt="Marcello Portela, Forest Engineering at UFLA. A tree grows on the open pages of the DemeterKit field notebook."></a>

I'm Marcello Portela, a Forest Engineering student at the Federal University of Lavras (UFLA) in Brazil. I'm an applied research and software development intern at LEMAF.

I write software for forest biometrics. In DemeterKit, I start with a spreadsheet of tree diameters and heights and build a 3D forest. In Forja, I start with a point cloud and work out the dimensions of a tree stem.

## Forja

<img src="assets/forja.webp" width="100%" alt="A LiDAR point cloud, a reconstructed tree stem with a cross section, and the GeoBioLab tree rising from an anvil.">

As part of GeoBioLab, we're studying trees along an avenue on the UFLA campus. I develop Forja to reconstruct stems from LiDAR scans and estimate wood volume while the trees are still standing.

I take virtual slices at different heights and calculate the area of the polygon that traces each cross section. To estimate the volume between two slices, I compare two formulas. **Smalian's** uses the mean of the two end areas. **Newton's** gives the midpoint area four times the weight of either end.

<p align="center"><strong>Smalian</strong> &nbsp; V = L(A₁ + A₂)/2 &nbsp;&nbsp;&nbsp; <strong>Newton</strong> &nbsp; V = L(A₁ + 4Aₘ + A₂)/6</p>

L is the length of the segment, A₁ and A₂ are its end areas, and Aₘ is the midpoint area. When the scanner picks up only one side of a stem, the area depends heavily on how I close the outline. If there aren't enough points to support a measurement, I leave that segment out of the sum and report a partial volume.

[Contact me for a Forja demo](https://www.linkedin.com/in/marcello-portela-5097673b2/)

## DemeterKit

<a href="https://demeterkit.vercel.app/#atlas"><img src="assets/mirante.webp" width="48%" alt="Lake and forest stands seen from the north lookout"></a><a href="https://demeterkit.vercel.app/#experiencia"><img src="assets/drone.webp" width="48%" alt="Drone flying through the stand"></a>

I created [DemeterKit](https://demeterkit.vercel.app/) to teach forest inventory and now lead its development in C++ and Unreal Engine 5. Across [34 lessons](https://demeterkit.vercel.app/#curso), students can fly a drone over [ten pine stands](https://demeterkit.vercel.app/#atlas), lay out sample plots and record measurements in a field notebook.

For [DemeterCIUFLA](https://github.com/MarcelloPortelaX/DemeterCIUFLA), I wanted to change the spatial arrangement of the trees while keeping their size distributions intact. I permuted planting positions within each plot, keeping each stem's diameter and height paired. Where several stems shared a position, I moved them together.

The 513 input records yielded **490 stems at 488 occupied positions** and 23 simulated planting gaps. I also checked each model's diameter at 1.30 m above ground. I'm interested in digital twins, and this experiment addressed one part of that work. I tested how faithfully a 3D scene reproduced the input data using simulated coordinates.

[Watch the simulator](https://demeterkit.vercel.app/#experiencia) &nbsp;&nbsp; [Read the methods and results in Portuguese](https://github.com/MarcelloPortelaX/DemeterCIUFLA/blob/main/results/material-e-metodos-resultados.md) &nbsp;&nbsp; [Watch the experiment](assets/demeter-ciufla-demo.mp4)

## From field measurements to inventory data

If I record a 20 cm diameter as 21 cm, I'm off by 5%. For a circular cross section, that translates to a **10.25% overestimate** of the area because diameter is squared. That's one reason I go back to the field measurements when a value stands out on a plot.

I built [DemeterDashboard](https://github.com/MarcelloPortelaX/DemeterDashboard) in Python with Dash and Plotly to compare forest stands. The [basal area calculation](https://github.com/MarcelloPortelaX/DemeterDashboard/blob/main/demeter/metrics.py) takes diameter at breast height (DBH) in centimetres. Dividing by 200 gives the radius in metres, so the resulting area is in square metres.

I built [DemeterGIS](https://github.com/MarcelloPortelaX/DemeterGIS) to view local maps alongside their attribute tables on a desktop. [DemeterCarbono](https://github.com/MarcelloPortelaX/DemeterCarbono) gave me a chance to explore mobile development with TypeScript, React Native and Expo. Field teams can map a property boundary and record observations offline, then sync later to screen sites for restoration and agroforestry.

## JavaScript experiments

<p align="center">
  <img src="assets/lilium.webp" width="46%" alt="A purple lily blooming in Lilium">
  <img src="assets/portal.webp" width="46%" alt="The green portal effect from Arcane Cam">
</p>

In **Lilium**, I modelled each petal's curvature in 3D and staggered the timing of the bloom. In **Arcane Cam**, I used MediaPipe to track hand movements through a webcam. Drawing a circle in the air with my index finger opens the green portal.

For [DemeterRealm](https://github.com/MarcelloPortelaX/DemeterRealm), I drew a tree in Canvas and turned its branches into a menu. [Explore the interactive tree](https://marcelloportelax.github.io/DemeterRealm/).

## At UFLA

I coordinate science communication at NEMAF and work with the Enactus UFLA management team and Projeto Recriar. I also helped organise VII MensuFlor.

[Marcello Portela on LinkedIn](https://www.linkedin.com/in/marcello-portela-5097673b2/)
