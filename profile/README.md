<div align="center">

# 📞 AI Voice-Phishing Prevention Project

**Detecting voice-phishing calls from speech transcripts with Korean language models — and warning the user in real time.**

<img src="https://img.shields.io/badge/2023-Project-0B2545?style=flat-square"/> <img src="https://img.shields.io/badge/ACK%202023-Paper-1F5F8B?style=flat-square"/> <img src="https://img.shields.io/badge/KITWA-Encouragement%20Award-E97627?style=flat-square"/>

</div>

## What it does

```
call audio ──► AWS S3 ──► AWS Transcribe (STT) ──► text classifier ──► result on S3
                                                    (KoBigBird / DeBERTa)      │
                                                                ┌──────────────┴──────────────┐
                                                         web alert page               Raspberry Pi LED
                                                       (red = phishing / green = safe)
```

## Repositories

| Repo | Role |
|---|---|
| [NLP_CustomModel](https://github.com/Voice-Phishing-Prevention-Project/NLP_CustomModel) | Text classifiers: KoBigBird + KR-BERT custom model (R-BERT style), DeBERTa, RoBERTa, inference notebook |
| [Text_Data_Augmentation_through_Word_Insertion](https://github.com/Voice-Phishing-Prevention-Project/Text_Data_Augmentation_through_Word_Insertion) · [Deleting_a_Word](https://github.com/Voice-Phishing-Prevention-Project/Text_Data_Augmentation_through_Deleting_a_Word) · [Grammar_change](https://github.com/Voice-Phishing-Prevention-Project/Data_Augmentation_Through_Grammar_change) | Text augmentation for the small phishing corpus |
| [Data_Auto_Upload_Forward_AWS](https://github.com/Voice-Phishing-Prevention-Project/Data_Auto_Upload_Forward_AWS) · [Data_Auto_Upload_Forward_Google_Colab](https://github.com/Voice-Phishing-Prevention-Project/Data_Auto_Upload_Forward_Google_Colab) | Upload call files to S3 / Colab |
| [Read_File_From_AWS](https://github.com/Voice-Phishing-Prevention-Project/Read_File_From_AWS) | Read classification results back from S3 |
| [RaspberryPi_Scripts_in_Python](https://github.com/Voice-Phishing-Prevention-Project/RaspberryPi_Scripts_in_Python) | LED alert device |
| [Groom_Web_Codes](https://github.com/Voice-Phishing-Prevention-Project/Groom_Web_Codes) | Flask alert web page |
| [Materials_Related_to_Thesis](https://github.com/Voice-Phishing-Prevention-Project/Materials_Related_to_Thesis) · [FInal_Video](https://github.com/Voice-Phishing-Prevention-Project/FInal_Video) | Paper materials and demo video |

## Output

- **Paper** — *NLP 알고리즘을 활용한 AI 보이스피싱 탐지 솔루션*, ACK 2023 (Korea Information Processing Society)
- **Award** — Encouragement Award, Korea IT Women Enterprise Association (2023.11)
- Also presented at the 2023 AI/SW training program project showcase

## Team

ACK 2023 authors: 김태경, 박은주, 박지원 (team lead · language-model training), 한아림

## Notes on data

- Phishing calls: 370 recordings from the Financial Supervisory Service's public "그놈 목소리" archive, transcribed with AWS Transcribe.
- Normal calls: 9,698 call-center dialogues (finance/insurance, transfer, loan) from AI Hub.
- Phishing text was augmented to 15,612 samples to reduce class imbalance.
- Neither source dataset is redistributed in these repositories.
