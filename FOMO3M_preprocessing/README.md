# FOMO3M Preprocessing Scripts

FOMO3M (2,800,476 scans) is FOMO300K plus 30 further sources. Most of these sources do not allow redistribution, so FOMO3M is released as a recipe: the [FOMO3M dataset card](https://huggingface.co/datasets/FOMO-MRI/FOMO3M) explains how to get access to each source, and the scripts below rebuild it in the same format as FOMO300K.

## Preprocessing Scripts

The scripts are available [here](https://github.com/Sllambias/asparagus_preprocessing/tree/main/asparagus_preprocessing/datasets_pretraining). FOMO3M consists of:

- **FOMO300K**: `PT001` to `PT036`. Download it directly from [Hugging Face](https://huggingface.co/datasets/FOMO-MRI/FOMO300K) (see [`FOMO300K_preprocessing/`](../FOMO300K_preprocessing/)).
- **30 further sources**: `PT038_OASIS3`, `PT039_A4Learn`, `PT041_HABS_HD`, `PT042_ADNI`, `PT043_IDEAS_PET`, `PT044_NIFD`, `PT045_ISYB`, `PT046_CHCP`, `PT047_ICBM`, `PT048_ADNIDOD`, `PT049_BCBM_RadioGenomics`, `PT050_PPMI`, `PT051_4RTNI`, `PT052_AIBL`, `PT053_BHRC`, `PT054_CCNP`, `PT055_MIRIAD`, `PT056_PNC`, `PT057_PREVENT-AD`, `PT058_NSPN-U-Change`, `PT061_EDEN2020`, `PT062_EDEN2020_Healthy`, `PT065_HCP_MGH`, `PT066_MGH_CDMD`, `PT067_NACC`, `PT068_Healthy_MR_Database`, `PT069_SCAN`, `PT070_POINTER`, `PT071_BIND`, `PT072_MR_RATE`.

Not every number between `PT038` and `PT072` belongs to FOMO3M; use only the scripts listed above.

### Usage

Request access to each source and download it as described in its folder of the [FOMO3M dataset card](https://huggingface.co/datasets/FOMO-MRI/FOMO3M). Then run each script with the same flags as for FOMO300K:
```bash
python PT0XX_DatasetX.py --bidsify --save-dset-metadata --save-as-nifti
```

Scan counts can differ from the paper if a source has released a new version since.

## Citation
If you use FOMO3M or these preprocessing scripts, please cite both papers, together with every source dataset you use, as its provider requires:
```bibtex
@article{Munk2026scaling,
  title={Scaling Enables Generalist Brain MRI Foundation Models},
  author={Munk, Asbj{\o}rn and Cerri, Stefano and Ambsdorf, Jakob and Penchev, Daniel and Rocamora Garc{\'\i}a, Pablo and Llambias, Sebastian N{\o}rgaard and Benros, Michael Eriksen and Iglesias, Juan Eugenio and Nielsen, Mads},
  journal={arXiv preprint arXiv:2612.07385},
  year={2026},
  url={https://arxiv.org/abs/2612.07385}
}

@article{Cerri2026large,
  title={A large-scale heterogeneous 3D magnetic resonance brain imaging dataset for self-supervised learning},
  author={Cerri, Stefano and Munk, Asbj{\o}rn and Llambias, Sebastian N{\o}rgaard and Ambsdorf, Jakob and Machnio, Julia and Nersesjan, Vardan and Hedeager Krag, Christian and Liu, Peirong and Rocamora Garc{\'\i}a, Pablo and Mehdipour Ghazi, Mostafa and Boesen, Mikael and Benros, Michael Eriksen and Iglesias, Juan Eugenio and Nielsen, Mads},
  journal={arXiv preprint arXiv:2506.14432},
  year={2026},
  url={https://arxiv.org/abs/2506.14432}
}
```
