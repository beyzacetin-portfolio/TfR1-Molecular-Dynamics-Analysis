Molecular Dynamics Analysis of Human Transferrin Receptor 1 (TfR1)

Project Overview

This project explores the structural dynamics and inter-chain interactions of human Transferrin Receptor 1 (TfR1) through molecular dynamics simulation and computational trajectory analysis.

The aim was to gain practical experience in molecular dynamics, protein structural analysis, and computational approaches to studying biomolecular interactions.

Computational Methods

Molecular Dynamics: OpenMM

Trajectory Analysis: MDTraj

Structural Visualization: PyMOL and py3Dmol

Dimensionality Reduction: Principal Component Analysis (PCA)

Conformational Clustering: K-means

Elastic Network Models: ProDy (ANM and GNM)

Additional Analysis: Protein interface contacts, hydrogen bonds, salt bridges, RMSD, RMSF and radius of gyration.

Simulation Details

Protein: Human Transferrin Receptor 1 (TfR1)

Structure: PDB 11QC

System: Homodimeric extracellular protein model

Simulation engine: OpenMM

Production simulation: 1 ns

Production steps: 500,000

Trajectory frames: 90

Key Observations

The trajectory analysis provided insights into:

Overall structural deviations and residue-level flexibility.

Global protein compactness.

Dominant collective motions identified through PCA.

Conformational clustering.

Inter-chain hydrogen bonds, salt bridges and interface contacts.

The first two principal components accounted for approximately 35.25% of the total variance in the analyzed trajectory.

Limitations

This is an exploratory pilot study rather than a comprehensive characterization of TfR1 dynamics.

The production simulation was limited to 1 ns.

The model was analyzed without its original glycans.

The system did not include a membrane environment.

No antibody or ligand-bound complex was simulated.

The results should not be interpreted as evidence of binding affinity or long-term structural stability.

Project Motivation

This project represents an initial step in connecting my pharmaceutical sciences background with structural biology, molecular dynamics, and computational approaches to understanding protein interactions.

I developed this workflow to gain practical experience with simulation preparation, trajectory analysis, structural interpretation, and computational tools used in biomolecular research.

Technologies

Python | OpenMM | MDTraj | ProDy | Biopython | MDAnalysis | PyMOL | py3Dmol | NumPy | Pandas | Scikit-learn

Exploratory computational project developed for learning and research experience.
