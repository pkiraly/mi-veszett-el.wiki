# notes for the 2025 English paper

* fig. 10. - img/abundance/v04.2/richness.en.png
* fig. 11. - img/abundance/v04.2/richnes-format-bw.en.png
* fig. 12. - img/abundance/v04.2/richnes-lang-bw.en.png
* fig. 13. - img/abundance/v04/3-fazisu-becsles.en.png
* fig. 14. - János' image
* fig. 15. - Google Presentation
* fig. 16. - img/abundance/v04/simulation-graph-bw.en.png
* fig. 17. - img/abundance/v04/diversity-correlation.en.png

## Generating the images:

scripts/abundance/richness-v5.R
- input:
  - scripts/abundance/outputs4_v2/v4abundance_full/overview.csv
  - scripts/abundance/outputs4_v2/v4abundance_full/estimation.csv
- output:
  - img/abundance/v04.2/richness-1600.png
  - img/abundance/v04.2/richness.en.png <br>(= _Fig. 8. Minimum completeness of regional Hungarica according to status S2_)

scripts/abundance/richness-format-v4.2.R
- input:
    - scripts/abundance/outputs4_v2/v4format_XXX.csv
    - scripts/abundance/outputs4_v2/v4format_XXX/estimation.csv
    - scripts/abundance/outputs4_v2/v4format_XXX/overview.csv
    - data_raw/v04/abundance/iti/format_stat.csv
- output:
    - img/abundance/v04.2/richnes-format-bw.png
    - img/abundance/v04.2/richnes-format-bw.en.png <br>(= _Fig. 9. Estimation by format for regional Hungarica according to status S2_)
    - scripts/abundance/outputs4_v2/all-formats.csv

scripts/abundance/richness-lang-v4.2.R
- input:
    - scripts/abundance/outputs4_v2/v4lang_XXX.csv
    - scripts/abundance/outputs4_v2/v4lang_XXX/estimation.csv
    - scripts/abundance/outputs4_v2/v4lang_XXX/overview.csv
    - data_raw/v04/abundance/iti/lang_stat.csv
- output:
    - img/abundance/v04.2/richnes-lang-bw.png
    - img/abundance/v04.2/richnes-lang-bw.en.png <br>(= _Fig. 10. Estimation by language of the regional Hungarica according to status S2_)
    - scripts/abundance/outputs4_v2/all-languages.csv

scripts/abundance/3-fazisu-becsles-v4.R
- input:
    - data_raw/rmny-v04.rds
    - scripts/abundance/outputs4/rmk_basis/estimation.csv
    - scripts/abundance/outputs4/rmk_basis/overview.csv
    - scripts/abundance/outputs4/s1_basis/estimation.csv
    - scripts/abundance/outputs4/s1_basis/overview.csv
    - scripts/abundance/outputs4/s2_basis/estimation.csv
    - scripts/abundance/outputs4/s2_basis/overview.csv
- output:
    - img/abundance/v04/3-fazisu-becsles.en.png <br>(= _Fig. 11. Estimations for regional Hungarica between 1473 and 1600
according to status S0, S1 and S2_)
    - data_raw/v04/3-fazisu-becsles.csv

scripts/abundance/simulation-graph4.R
- input:
    - scripts/abundance/outputs4/s1_basis/estimation.csv
    - scripts/abundance/outputs4/s1_basis/overview.csv
    - scripts/abundance/outputs4/s2_basis/estimation.csv
    - scripts/abundance/outputs4/s2_basis/overview.csv
    - scripts/abundance/outputs4
        /{s1,s2,heltai,latin}_{plus,plus_minimal,unique,increased}
        /{estimation,overview}.csv
- output:
    - img/abundance/v04/simulation-graph-bw.png
    - img/abundance/v04/simulation-graph-bw.en.png
    - img/abundance/v04/korrelacio.png
    - scripts/abundance/outputs4/all-estimations.csv
    - img/abundance/v04/szimulacio.png

scripts/abundance/diversity-correlation.R
- input:
    - scripts/abundance/outputs4
        /{rmk,s1,s2,heltai,latin}_{basis,plus,plus_minimal,unique,increased}
        /{estimation,overview}.csv
- output:
    - img/abundance/v04/diversity-correlation.png
    - img/abundance/v04/diversity-correlation.en.png
