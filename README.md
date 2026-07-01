## Deep Learning Models Comparative Analysis with PyTorch

> ⚠️ **Disclaimer**
>
> Please note that the provided datasets contain only a small sample of the data actually used. Additionally, certain Python snippets have been redacted because they contained explicitly racist, misogynistic, or homophobic text. The core objective of this study is to address the NLP challenges of hate speech, not to propagate such content.

### About the Project  
This project utilizes **two languages** (English and Portuguese) in its analysis, combining **multilabel** and **multiclass** classification strategies through the **Label Powerset** approach.  

---

### Project Components  
The provided materials include:  
- **Base code** of the developed models;  
- **Datasets** used in the analyses;  
- **Visualization scripts** for generating charts and tables, facilitating the interpretation of the data and the results obtained.  

The file structure is organized as follows:

```text
project
│   
└───graph
│   │   dataset_count.ipynb
│   │   metric_plot.ipynb
│
└───model_name_1*
│   │   model_1.ipynb
│   │
│   └───dataset
│       │   dataset_model_1.csv
│   
└───model_name_2*
    │   ...
```

<details>
  <summary><strong> Abstract (Click to expand)</strong></summary>

  <br>

  > The online environment has become indispensable for social interactions, with social media platforms playing a pivotal role in user communication. However, these platforms also facilitate the propagation of hate speech and offensive language, exacerbated by anonymity and rapid dissemination in the digital age. This study aims to elucidate the dynamics of online hate speech by analyzing key aspects and proposing categorization strategies based on deep learning models for both Multilabel and Multiclasse classification. To this end, four datasets were collected and preprocessed for the Multilabel problem, one in English and the other in Portuguese. These datasets served as inputs to LSTM models, which were implemented for both Multilabel and Multiclasse classification, in addition to leveraging a transfer learning approach. The results demonstrated that while Multilabel models offer greater flexibility for the simultaneous analysis of multiple categories, they struggle to capture correlations between factors. Conversely, Multiclasse models simplify the visualization of classes but require a more diverse dataset to address the complexity of the problem. Overall, the research yielded robust and consistent performance metrics, while also exposing challenges such as data imbalance in the Multiclasse context and highlighting the need for further investment in well-structured datasets.
</details>