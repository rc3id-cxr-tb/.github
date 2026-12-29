# RC3ID CXR-TB

Research organization for chest X-ray tuberculosis segmentation, evaluation, and on-device model quantization at the Research Center for Care and Control of Infectious Disease (RC3ID), Universitas Padjadjaran.

## Repositories

| Repository | Scope | Visibility |
|---|---|---|
| [auxiliary-segmentation](https://github.com/rc3id-cxr-tb/auxiliary-segmentation) | Mixed-supervision chest X-ray finding segmentation (Swin-MTFPN) | Private |
| [timika-datasets](https://github.com/rc3id-cxr-tb/timika-datasets) | Multi-source chest X-ray dataset harmonization scripts and cards | Private |
| [timika30k-dataset](https://github.com/rc3id-cxr-tb/timika30k-dataset) | Reproducibility pipeline for Timika-30K assembly, splits, and quality checks | Public |
| [bone-suppression-inference](https://github.com/rc3id-cxr-tb/bone-suppression-inference) | Batch bone suppression inference for frontal chest radiographs | Public |
| [ark-inference](https://github.com/rc3id-cxr-tb/ark-inference) | Multi-label chest X-ray inference using Ark+ Swin-Large 768 | Public |
| [research-cxr-localization](https://github.com/rc3id-cxr-tb/research-cxr-localization) | Earlier chest X-ray tuberculosis detection and lesion localization | Public |
| [quantization](https://github.com/rc3id-cxr-tb/quantization) | LiteRT (.tflite) conversion and on-device quantization | Private |
| [ZerXXX0/timika-30k](https://github.com/ZerXXX0/timika-30k) | External collaborator repository for BSML-Net training and evaluation | Public |

## Data privacy and licensing

- Never commit clinical radiographs, patient metadata, hospital identifiers, credentials, or private cloud links to any repository.
- Never commit model checkpoints trained on datasets with redistribution restrictions (such as MIMIC-CXR / MS-CXR or NLM Shenzhen) outside their licensed distribution channel.
- Keep dataset roots, credentials, and machine-specific paths out of version control.
