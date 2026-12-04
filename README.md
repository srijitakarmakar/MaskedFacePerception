# MaskedFacePerception

This repository hosts the data and code supporting [our study](https://doi.org/10.3389/fpsyg.2026.1671509) (Frontiers in Psychology, 2026) on the neural correlates of masked face perception across levels of face familiarity. 

## Data Availability

The repository contains raw and processed behavioral and EEG data, experiment codes, as well as codes for reproducing the analysis and figures presented in the manuscript.

The large raw EEG dataset (~15 GB uncompressed; ~5 GB as five compressed parts) is hosted on Zenodo and can be accessed [here](https://doi.org/10.5281/zenodo.15760254).

The processed EEG data and the behavioral data are in this repository (`EEG Data/` and `Behavioral Data/`); release v1.0 of the repository is archived on Zenodo [here](https://doi.org/10.5281/zenodo.15765139).

---

## Folder Structure

```
MaskedFacePerception/
├── Analysis and Figure Code/
│   ├── Behavior Analysis/
│   └── EEG Analysis/
    └── Figures/
├── Behavioral Data/
│   ├── Behavioral Measures/
│   └── Raw Data/
├── EEG Data/
│   ├── All Trials/
│   ├── Task Trials/
│   └── Raw Data/  (hosted on Zenodo)
├── Experiment Code/
├── README.md
├── LICENSE.md
└── .gitignore
```


## Citation

If you use this dataset or code in your research, please cite our paper:

Karmakar, S., Das, S., & Das, K. (2026). Visual exposure to masked faces benefits personally familiar but not famous face recognition. *Frontiers in Psychology*, 17, 1671509. https://doi.org/10.3389/fpsyg.2026.1671509

```bibtex
@article{karmakar2026maskedfaces,
  title   = {Visual exposure to masked faces benefits personally familiar but not famous face recognition},
  author  = {Karmakar, Srijita and Das, Subhajit and Das, Koel},
  journal = {Frontiers in Psychology},
  volume  = {17},
  pages   = {1671509},
  year    = {2026},
  doi     = {10.3389/fpsyg.2026.1671509}
}
```

To cite the code and data themselves (archived on Zenodo):

- **Code and behavioral data** (this repository, release v1.0):
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15765139.svg)](https://doi.org/10.5281/zenodo.15765139)
- **Raw EEG data:**
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15760254.svg)](https://doi.org/10.5281/zenodo.15760254)

```bibtex
@software{karmakar2025maskedfaces_code,
  title     = {Code and behavioral data for: Visual exposure to masked faces benefits personally familiar but not famous face recognition},
  author    = {Karmakar, Srijita and Das, Subhajit and Das, Koel},
  year      = {2025},
  version   = {v1.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.15765139},
  url       = {https://doi.org/10.5281/zenodo.15765139}
}

@misc{karmakar2025maskedfaces_eeg,
  title     = {Raw EEG data for: Visual exposure to masked faces benefits personally familiar but not famous face recognition},
  author    = {Karmakar, Srijita and Das, Subhajit and Das, Koel},
  year      = {2025},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.15760254},
  url       = {https://doi.org/10.5281/zenodo.15760254}
}
```

## License

This dataset and code are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Contact

If you have any questions or would like to collaborate, feel free to reach out to me at [srijita@ucsb.edu](mailto:srijita@ucsb.edu).


