## Contoh dataset json tanpa FO dan KG

### Diagram

```mermaid
graph LR
    A[chunk_id: 00123] --> B[text_chunk: الصوم هو أحد أركان الإسلام...]
    style B fill:#f9f,stroke:#333,stroke-width:2px,shape:rect
    
    A --> C[book_title]
    style C fill:#ffb6c1,stroke:#333,stroke-width:2px,shape:ellipse
    
    C --> D[ar: كتاب الفقه 1]
    C --> E[id: Kitab Fikih 1]
    C --> F[en: Book of Fiqh 1]
    style D fill:#add8e6,stroke:#333,stroke-width:2px,shape:rect
    style E fill:#add8e6,stroke:#333,stroke-width:2px,shape:rect
    style F fill:#add8e6,stroke:#333,stroke-width:2px,shape:rect
    
    A --> G[chapter]
    style G fill:#ffffe0,stroke:#333,stroke-width:2px,shape:ellipse
    
    G --> H[ar: الباب 3]
    G --> I[id: Bab 3]
    G --> J[en: Chapter 3]
    style H fill:#87cefa,stroke:#333,stroke-width:2px,shape:rect
    style I fill:#87cefa,stroke:#333,stroke-width:2px,shape:rect
    style J fill:#87cefa,stroke:#333,stroke-width:2px,shape:rect
    
    A --> K[section]
    style K fill:#ffebcd,stroke:#333,stroke-width:2px,shape:ellipse
    
    K --> L[ar: الفصل 2]
    K --> M[id: Pasal 2]
    K --> N[en: Section 2]
    style L fill:#ffa07a,stroke:#333,stroke-width:2px,shape:rect
    style M fill:#ffa07a,stroke:#333,stroke-width:2px,shape:rect
    style N fill:#ffa07a,stroke:#333,stroke-width:2px,shape:rect
    
    A --> O[context_before]
    style O fill:#ffdab9,stroke:#333,stroke-width:2px,shape:ellipse
    
    O --> P[ar: أركان الإسلام تتكون من خمسة...]
    O --> Q[id: Rukun Islam terdiri dari...]
    O --> R[en: The pillars of Islam consist...]
    style P fill:#e6e6fa,stroke:#333,stroke-width:2px,shape:rect
    style Q fill:#e6e6fa,stroke:#333,stroke-width:2px,shape:rect
    style R fill:#e6e6fa,stroke:#333,stroke-width:2px,shape:rect
    
    A --> S[context_after]
    style S fill:#e0ffff,stroke:#333,stroke-width:2px,shape:ellipse
    
    S --> T[ar: بجانب الصوم، الزكاة...]
    S --> U[id: Selain puasa, zakat...]
    S --> V[en: In addition to fasting...]
    style T fill:#ffdead,stroke:#333,stroke-width:2px,shape:rect
    style U fill:#ffdead,stroke:#333,stroke-width:2px,shape:rect
    style V fill:#ffdead,stroke:#333,stroke-width:2px,shape:rect
    
    A --> W[metadata]
    style W fill:#ffe4e1,stroke:#333,stroke-width:2px,shape:ellipse
    
    W --> X[content_type]
    X --> Y[ar: شرح قانوني]
    X --> Z[id: penjelasan hukum]
    X --> AA[en: legal explanation]
    style Y fill:#deb887,stroke:#333,stroke-width:2px,shape:rect
    style Z fill:#deb887,stroke:#333,stroke-width:2px,shape:rect
    style AA fill:#deb887,stroke:#333,stroke-width:2px,shape:rect
    
    W --> AB[keywords]
    AB --> AC[ar: صوم, أركان الإسلام...]
    AB --> AD[id: puasa, rukun Islam...]
    AB --> AE[en: fasting, pillars of Islam...]
    style AC fill:#d8bfd8,stroke:#333,stroke-width:2px,shape:rect
    style AD fill:#d8bfd8,stroke:#333,stroke-width:2px,shape:rect
    style AE fill:#d8bfd8,stroke:#333,stroke-width:2px,shape:rect
    
    W --> AF[difficulty: basic]
    W --> AG[author: Imam Al-Ghazali]
    style AF fill:#f0e68c,stroke:#333,stroke-width:2px,shape:rect
    style AG fill:#f0e68c,stroke:#333,stroke-width:2px,shape:rect
    
    A --> AH[qa_synthetic]
    style AH fill:#cd5c5c,stroke:#333,stroke-width:2px,shape:ellipse
    
    AH --> AI[question: What is fasting in Islam?]
    AH --> AJ[answer: Fasting is one of the pillars...]
    style AI fill:#b0e0e6,stroke:#333,stroke-width:2px,shape:rect
    style AJ fill:#b0e0e6,stroke:#333,stroke-width:2px,shape:rect
    
    A --> AK[cross_reference]
    AK --> AL[Book of Aqeedah 1, Chapter 5]
    style AK fill:#dda0dd,stroke:#333,stroke-width:2px,shape:rect
    style AL fill:#dda0dd,stroke:#333,stroke-width:2px,shape:rect
    
    A --> AM[user_feedback]
    style AM fill:#f4a460,stroke:#333,stroke-width:2px,shape:ellipse
    
    AM --> AN[ratings: 4.8]
    AM --> AO[comments: Penjelasannya jelas...]
    style AN fill:#ffe4b5,stroke:#333,stroke-width:2px,shape:rect
    style AO fill:#ffe4b5,stroke:#333,stroke-width:2px,shape:rect
```

### JSON

```json
{
  "chunk_id": "00123",
  "text_chunk": "الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم...",
  "book_title": {
    "ar": "كتاب الفقه 1",
    "id": "Kitab Fikih 1",
    "en": "Book of Fiqh 1"
  },
  "chapter": {
    "ar": "الباب 3",
    "id": "Bab 3",
    "en": "Chapter 3"
  },
  "section": {
    "ar": "الفصل 2",
    "id": "Pasal 2",
    "en": "Section 2"
  },
  "context_before": {
    "ar": "أركان الإسلام تتكون من خمسة أركان، أحدها هو الصوم.",
    "id": "Rukun Islam terdiri dari lima pilar, salah satunya adalah puasa.",
    "en": "The pillars of Islam consist of five pillars, one of which is fasting."
  },
  "context_after": {
    "ar": "بجانب الصوم، الزكاة أيضًا واجب يجب أن يلتزم به المسلمون.",
    "id": "Selain puasa, zakat juga merupakan kewajiban yang harus dipenuhi oleh umat Islam.",
    "en": "In addition to fasting, zakat is also an obligation that Muslims must fulfill."
  },
  "metadata": {
    "content_type": {
      "ar": "شرح قانوني",
      "id": "penjelasan hukum",
      "en": "legal explanation"
    },
    "keywords": {
      "ar": ["صوم", "أركان الإسلام", "عبادة"],
      "id": ["puasa", "rukun Islam", "ibadah"],
      "en": ["fasting", "pillars of Islam", "worship"]
    },
    "difficulty": {
      "ar": "أساسي",
      "id": "basic",
      "en": "basic"
    },
    "concepts": {
      "ar": ["التوحيد", "عبادة"],
      "id": ["tauhid", "ibadah"],
      "en": ["monotheism", "worship"]
    },
    "relevancy_score": 0.9,
    "source_language": {
      "ar": "العربية",
      "id": "Bahasa Arab",
      "en": "Arabic"
    },
    "translation_available": true,
    "author": {
      "ar": "الإمام الغزالي",
      "id": "Imam Al-Ghazali",
      "en": "Imam Al-Ghazali"
    },
    "publication_date": {
      "ar": "2024-01-01",
      "id": "2024-01-01",
      "en": "2024-01-01"
    }
  },
  "qa_synthetic": {
    "question": {
      "ar": "ما هو الصوم في الإسلام؟",
      "id": "Apa itu puasa dalam Islam?",
      "en": "What is fasting in Islam?"
    },
    "answer": {
      "ar": "الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم قد استوفى الشروط.",
      "id": "Puasa adalah salah satu rukun Islam yang wajib dilaksanakan oleh setiap Muslim yang telah memenuhi syarat.",
      "en": "Fasting is one of the pillars of Islam that must be observed by every Muslim who meets the conditions."
    },
    "answer_confidence": "high"
  },
  "cross_reference": {
    "ar": ["كتاب العقيدة 1، الباب 5"],
    "id": ["Kitab Akidah 1, Bab 5"],
    "en": ["Book of Aqeedah 1, Chapter 5"]
  },
  "additional_context": {
    "historical_context": {
      "ar": "تم ذكر الصوم في القرآن الكريم في عدة آيات، منها سورة البقرة.",
      "id": "Puasa disebut dalam Al-Qur'an di beberapa ayat, termasuk Surah Al-Baqarah.",
      "en": "Fasting is mentioned in the Quran in several verses, including Surah Al-Baqarah."
    },
    "practical_application": {
      "ar": "يمارس المسلمون الصوم في شهر رمضان ويعتبر من أهم أشكال العبادة.",
      "id": "Muslim menjalankan puasa di bulan Ramadan dan dianggap sebagai salah satu bentuk ibadah yang penting.",
      "en": "Muslims observe fasting during the month of Ramadan and it is considered one of the most important forms of worship."
    }
  },
  "user_feedback": {
    "ratings": 4.8,
    "comments": [
      "Penjelasannya jelas dan mudah dipahami.",
      "Perlu lebih banyak contoh."
    ]
  },
  "timestamp": "2024-10-21T15:30:00Z"
}
```

## Contoh dengan FO dan KG

### Diagram

```mermaid
graph LR;
    A[Chunk ID: 00123]:::chunk --> B[Text Chunk: الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم...]:::text_chunk
    A --> C[Book Title]:::title
    C -->|ar| D[كتاب الفقه 1]:::lang_ar
    C -->|id| E[Kitab Fikih 1]:::lang_id
    C -->|en| F[Book of Fiqh 1]:::lang_en

    A --> G[Chapter]:::chapter
    G -->|ar| H[الباب 3]:::lang_ar
    G -->|id| I[Bab 3]:::lang_id
    G -->|en| J[Chapter 3]:::lang_en

    A --> K[Section]:::section
    K -->|ar| L[الفصل 2]:::lang_ar
    K -->|id| M[Pasal 2]:::lang_id
    K -->|en| N[Section 2]:::lang_en

    A --> O[Context Before]:::context
    O -->|ar| P[أركان الإسلام تتكون من خمسة أركان، أحدها هو الصوم.]:::lang_ar
    O -->|id| Q[Rukun Islam terdiri dari lima pilar, salah satunya adalah puasa.]:::lang_id
    O -->|en| R[The pillars of Islam consist of five pillars, one of which is fasting.]:::lang_en

    A --> S[Context After]:::context
    S -->|ar| T[بجانب الصوم، الزكاة أيضًا واجب يجب أن يلتزم به المسلمون.]:::lang_ar
    S -->|id| U[Selain puasa, zakat juga merupakan kewajiban yang harus dipenuhi oleh umat Islam.]:::lang_id
    S -->|en| V[In addition to fasting, zakat is also an obligation that Muslims must fulfill.]:::lang_en

    A --> W[Metadata]:::metadata
    W --> X[Content Type]:::content_type
    X -->|ar| Y[شرح قانوني]:::lang_ar
    X -->|id| Z[penjelasan hukum]:::lang_id
    X -->|en| AA[legal explanation]:::lang_en

    W --> AB[Keywords]:::keywords
    AB -->|ar| AC[صوم, أركان الإسلام, عبادة]:::lang_ar
    AB -->|id| AD[puasa, rukun Islam, ibadah]:::lang_id
    AB -->|en| AE[fasting, pillars of Islam, worship]:::lang_en

    W --> AF[Difficulty]:::difficulty
    AF -->|ar| AG[أساسي]:::lang_ar
    AF -->|id| AH[basic]:::lang_id
    AF -->|en| AI[basic]:::lang_en

    W --> AJ[Concepts]:::concepts
    AJ -->|ar| AK[التوحيد, عبادة]:::lang_ar
    AJ -->|id| AL[tauhid, ibadah]:::lang_id
    AJ -->|en| AM[monotheism, worship]:::lang_en

    W --> AN[Relevancy Score: 0.9]:::relevancy
    W --> AO[Source Language]:::source_lang
    AO -->|ar| AP[العربية]:::lang_ar
    AO -->|id| AQ[Bahasa Arab]:::lang_id
    AO -->|en| AR[Arabic]:::lang_en

    W --> AS[Translation Available: true]:::translation

    W --> AT[Author]:::author
    AT -->|ar| AU[الإمام الغزالي]:::lang_ar
    AT -->|id| AV[Imam Al-Ghazali]:::lang_id
    AT -->|en| AW[Imam Al-Ghazali]:::lang_en

    W --> AX[Publication Date]:::publication_date
    AX -->|ar| AY[2024-01-01]:::lang_ar
    AX -->|id| AZ[2024-01-01]:::lang_id
    AX -->|en| BA[2024-01-01]:::lang_en

    A --> BB[QA Synthetic]:::qa_synthetic
    BB --> BC[Question]:::question
    BC -->|ar| BD[ما هو الصوم في الإسلام؟]:::lang_ar
    BC -->|id| BE[Apa itu puasa dalam Islam?]:::lang_id
    BC -->|en| BF[What is fasting in Islam?]:::lang_en

    BB --> BG[Answer]:::answer
    BG -->|ar| BH[الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم قد استوفى الشروط.]:::lang_ar
    BG -->|id| BI[Puasa adalah salah satu rukun Islam yang wajib dilaksanakan oleh setiap Muslim yang telah memenuhi syarat.]:::lang_id
    BG -->|en| BJ[Fasting is one of the pillars of Islam that must be observed by every Muslim who meets the conditions.]:::lang_en

    BB --> BK[Answer Confidence: high]:::confidence

    A --> BL[Cross Reference]:::cross_ref
    BL -->|ar| BM[كتاب العقيدة 1، الباب 5]:::lang_ar
    BL -->|id| BN[Kitab Akidah 1, Bab 5]:::lang_id
    BL -->|en| BO[Book of Aqeedah 1, Chapter 5]:::lang_en

    A --> BP[Additional Context]:::additional_context
    BP --> BQ[Historical Context]:::historical_context
    BQ -->|ar| BR[تم ذكر الصوم في القرآن الكريم في عدة آيات، منها سورة البقرة.]:::lang_ar
    BQ -->|id| BS[Puasa disebut dalam Al-Qur'an di beberapa ayat, termasuk Surah Al-Baqarah.]:::lang_id
    BQ -->|en| BT[Fasting is mentioned in the Quran in several verses, including Surah Al-Baqarah.]:::lang_en

    BP --> BU[Practical Application]:::practical_application
    BU -->|ar| BV[يمارس المسلمون الصوم في شهر رمضان ويعتبر من أهم أشكال العبادة.]:::lang_ar
    BU -->|id| BW[Muslim menjalankan puasa di bulan Ramadan dan dianggap sebagai salah satu bentuk ibadah yang penting.]:::lang_id
    BU -->|en| BX[Muslims observe fasting during the month of Ramadan and it is considered one of the most important forms of worship.]:::lang_en

    A --> BY[User Feedback]:::user_feedback
    BY --> BZ[Ratings: 4.8]:::ratings
    BY --> CA[Comments]:::comments
    CA -->|1| CB[Penjelasannya jelas dan mudah dipahami.]:::comment
    CA -->|2| CC[Perlu lebih banyak contoh.]:::comment

    A --> CD[Foundational Ontology]:::foundational
    CD --> CE[Concepts]:::concepts
    CE --> CF[Concept]:::concept
    CF --> CG[Name]:::name
    CG -->|ar| CH[الصوم]:::lang_ar
    CG -->|id| CI[Puasa]:::lang_id
    CG -->|en| CJ[Fasting]:::lang_en

    CF --> CK[Definition]:::definition
    CK -->|ar| CL[الامتناع عن الطعام والشراب من الفجر حتى غروب الشمس.]:::lang_ar
    CK -->|id| CM[Menahan diri dari makan dan minum dari fajar hingga terbenam matahari.]:::lang_id
    CK -->|en| CN[Abstaining from food and drink from dawn until sunset.]:::lang_en

    CF --> CO[Relationships]:::relationships
    CO -->|1| CP[Relationship]:::relationship
    CP -->|Type: is_a| CQ[Related To]:::related_to
    CQ -->|ar| CR[ركن الإسلام]:::lang_ar
    CQ -->|id| CS[Rukun Islam]:::lang_id
    CQ -->|en| CT[Pillar of Islam]:::lang_en

    CO -->|2| CU[Relationship]:::relationship
    CU -->|Type: has_benefit| CV[Related To]:::related_to
    CV -->|ar| CW[التقرب إلى الله]:::lang_ar
    CV -->|id| CX[Dekat kepada Allah]:::lang_id
    CV -->|en| CY[Drawing closer to God]:::lang_en

    A --> CZ[Knowledge Graph]:::knowledge_graph
    CZ --> DA[Nodes]:::nodes
    DA --> DB[Node 1]:::node
    DB -->|ID: node_1| DC[Label]:::label
    DC -->|ar| DD[الصوم]:::lang_ar
    DC -->|id| DE[Puasa]:::lang_id
    DC -->|en| DF[Fasting]:::lang_en
    DB --> DG[Description]:::description
    DG -->|ar| DH[أحد أركان الإسلام.]:::lang_ar
    DG -->|id| DI[Salah satu rukun Islam.]:::lang_id
    DG -->|en| DJ[One of the pillars of Islam.]:::lang_en

    DA --> DK[Node 2]:::node
    DK -->|ID: node_2| DL[Label]:::label
    DL -->|ar| DM[الصلاة]:::lang_ar
    DL -->|id| DN[Shalat]:::lang_id
    DL -->|en| DO[Prayer]:::lang_en
    DK --> DP[Description]:::description
    DP -->|ar| DQ[عبادة يومية.]:::lang_ar
    DP -->|id| DR[Ibadah harian.]:::lang_id
    DP -->|en| DS[Daily worship.]:::lang_en

    A --> DT[Summary]:::summary
    DT -->|ar| DU[الصوم هو أحد الأركان الأساسية للإسلام ويعكس العبادة والطاعة لله.]:::lang_ar
    DT -->|id| DV[Puasa adalah salah satu rukun dasar Islam yang mencerminkan ibadah dan ketaatan kepada Allah.]:::lang_id
    DT -->|en| DW[Fasting is one of the fundamental pillars of Islam that reflects worship and obedience to God.]:::lang_en

    classDef chunk fill:#f9f,stroke:#333,stroke-width:2px;
    classDef text_chunk fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef title fill:#f1c40f,stroke:#333,stroke-width:1px;
    classDef chapter fill:#2ecc71,stroke:#333,stroke-width:1px;
    classDef section fill:#e67e22,stroke:#333,stroke-width:1px;
    classDef context fill:#3498db,stroke:#333,stroke-width:1px;
    classDef metadata fill:#e74c3c,stroke:#333,stroke-width:1px;
    classDef keywords fill:#8e44ad,stroke:#333,stroke-width:1px;
    classDef difficulty fill:#d35400,stroke:#333,stroke-width:1px;
    classDef concepts fill:#2980b9,stroke:#333,stroke-width:1px;
    classDef relevancy fill:#16a085,stroke:#333,stroke-width:1px;
    classDef translation fill:#c0392b,stroke:#333,stroke-width:1px;
    classDef author fill:#7f8c8d,stroke:#333,stroke-width:1px;
    classDef publication_date fill:#bdc3c7,stroke:#333,stroke-width:1px;
    classDef qa_synthetic fill:#f39c12,stroke:#333,stroke-width:1px;
    classDef question fill:#dff9fb,stroke:#333,stroke-width:1px;
    classDef answer fill:#f8c471,stroke:#333,stroke-width:1px;
    classDef confidence fill:#c7f9cc,stroke:#333,stroke-width:1px;
    classDef cross_ref fill:#e3e3e3,stroke:#333,stroke-width:1px;
    classDef additional_context fill:#ffccbc,stroke:#333,stroke-width:1px;
    classDef user_feedback fill:#e1bee7,stroke:#333,stroke-width:1px;
    classDef foundational fill:#cfd8dc,stroke:#333,stroke-width:1px;
    classDef knowledge_graph fill:#ffe0b2,stroke:#333,stroke-width:1px;
```

### JSON

```json
{
  "chunk_id": "00123",
  "text_chunk": "الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم...",
  "book_title": {
    "ar": "كتاب الفقه 1",
    "id": "Kitab Fikih 1",
    "en": "Book of Fiqh 1"
  },
  "chapter": {
    "ar": "الباب 3",
    "id": "Bab 3",
    "en": "Chapter 3"
  },
  "section": {
    "ar": "الفصل 2",
    "id": "Pasal 2",
    "en": "Section 2"
  },
  "context_before": {
    "ar": "أركان الإسلام تتكون من خمسة أركان، أحدها هو الصوم.",
    "id": "Rukun Islam terdiri dari lima pilar, salah satunya adalah puasa.",
    "en": "The pillars of Islam consist of five pillars, one of which is fasting."
  },
  "context_after": {
    "ar": "بجانب الصوم، الزكاة أيضًا واجب يجب أن يلتزم به المسلمون.",
    "id": "Selain puasa, zakat juga merupakan kewajiban yang harus dipenuhi oleh umat Islam.",
    "en": "In addition to fasting, zakat is also an obligation that Muslims must fulfill."
  },
  "metadata": {
    "content_type": {
      "ar": "شرح قانوني",
      "id": "penjelasan hukum",
      "en": "legal explanation"
    },
    "keywords": {
      "ar": ["صوم", "أركان الإسلام", "عبادة"],
      "id": ["puasa", "rukun Islam", "ibadah"],
      "en": ["fasting", "pillars of Islam", "worship"]
    },
    "difficulty": {
      "ar": "أساسي",
      "id": "basic",
      "en": "basic"
    },
    "concepts": {
      "ar": ["التوحيد", "عبادة"],
      "id": ["tauhid", "ibadah"],
      "en": ["monotheism", "worship"]
    },
    "relevancy_score": 0.9,
    "source_language": {
      "ar": "العربية",
      "id": "Bahasa Arab",
      "en": "Arabic"
    },
    "translation_available": true,
    "author": {
      "ar": "الإمام الغزالي",
      "id": "Imam Al-Ghazali",
      "en": "Imam Al-Ghazali"
    },
    "publication_date": {
      "ar": "2024-01-01",
      "id": "2024-01-01",
      "en": "2024-01-01"
    }
  },
  "qa_synthetic": {
    "question": {
      "ar": "ما هو الصوم في الإسلام؟",
      "id": "Apa itu puasa dalam Islam?",
      "en": "What is fasting in Islam?"
    },
    "answer": {
      "ar": "الصوم هو أحد أركان الإسلام الواجب تنفيذها من قبل كل مسلم قد استوفى الشروط.",
      "id": "Puasa adalah salah satu rukun Islam yang wajib dilaksanakan oleh setiap Muslim yang telah memenuhi syarat.",
      "en": "Fasting is one of the pillars of Islam that must be observed by every Muslim who meets the conditions."
    },
    "answer_confidence": "high"
  },
  "cross_reference": {
    "ar": ["كتاب العقيدة 1، الباب 5"],
    "id": ["Kitab Akidah 1, Bab 5"],
    "en": ["Book of Aqeedah 1, Chapter 5"]
  },
  "additional_context": {
    "historical_context": {
      "ar": "تم ذكر الصوم في القرآن الكريم في عدة آيات، منها سورة البقرة.",
      "id": "Puasa disebut dalam Al-Qur'an di beberapa ayat, termasuk Surah Al-Baqarah.",
      "en": "Fasting is mentioned in the Quran in several verses, including Surah Al-Baqarah."
    },
    "practical_application": {
      "ar": "يمارس المسلمون الصوم في شهر رمضان ويعتبر من أهم أشكال العبادة.",
      "id": "Muslim menjalankan puasa di bulan Ramadan dan dianggap sebagai salah satu bentuk ibadah yang penting.",
      "en": "Muslims observe fasting during the month of Ramadan and it is considered one of the most important forms of worship."
    }
  },
  "user_feedback": {
    "ratings": 4.8,
    "comments": [
      "Penjelasannya jelas dan mudah dipahami.",
      "Perlu lebih banyak contoh."
    ]
  },
  "foundational_ontology": {
    "concepts": [
      {
        "name": {
          "ar": "الصوم",
          "id": "Puasa",
          "en": "Fasting"
        },
        "definition": {
          "ar": "الامتناع عن الطعام والشراب من الفجر حتى غروب الشمس.",
          "id": "Menahan diri dari makan dan minum dari fajar hingga terbenam matahari.",
          "en": "Abstaining from food and drink from dawn until sunset."
        },
        "relationships": [
          {
            "type": "is_a",
            "related_to": {
              "ar": "ركن الإسلام",
              "id": "Rukun Islam",
              "en": "Pillar of Islam"
            }
          },
          {
            "type": "has_benefit",
            "related_to": {
              "ar": "التقرب إلى الله",
              "id": "Dekat kepada Allah",
              "en": "Drawing closer to God"
            }
          }
        ]
      }
    ]
  },
  "knowledge_graph": {
    "nodes": [
      {
        "id": "node_1",
        "label": {
          "ar": "الصوم",
          "id": "Puasa",
          "en": "Fasting"
        },
        "description": {
          "ar": "أحد أركان الإسلام.",
          "id": "Salah satu rukun Islam.",
          "en": "One of the pillars of Islam."
        }
      },
      {
        "id": "node_2",
        "label": {
          "ar": "الإسلام",
          "id": "Islam",
          "en": "Islam"
        },
        "description": {
          "ar": "ديانة توحيدية.",
          "id": "Agama monoteistik.",
          "en": "Monotheistic religion."
        }
      },
      {
        "id": "node_3",
        "label": {
          "ar": "العبادة",
          "id": "Ibadah",
          "en": "Worship"
        },
        "description": {
          "ar": "الأنشطة التي يقوم بها المسلم لتقرب إلى الله.",
          "id": "Kegiatan yang dilakukan Muslim untuk mendekatkan diri kepada Allah.",
          "en": "Activities performed by Muslims to draw closer to God."
        }
      }
    ],
    "edges": [
      {
        "source": "node_1",
        "target": "node_2",
        "relationship": {
          "ar": "جزء من",
          "id": "Bagian dari",
          "en": "Part of"
        }
      },
      {
        "source": "node_1",
        "target": "node_3",
        "relationship": {
          "ar": "نوع من",
          "id": "Jenis dari",
          "en": "Type of"
        }
      }
    ]
  },
  "timestamp": "2024-10-21T15:30:00Z"
}
```

## Penjelasan Elemen Dataset

### 1. chunk_id

ID unik untuk setiap potongan teks dalam dataset. Ini berfungsi sebagai pengenal untuk memudahkan referensi.

### 2. text_chunk

Potongan teks yang berisi informasi atau penjelasan. Dalam kasus ini, teksnya dalam bahasa Arab.

### 3. book_title

Judul buku yang mencakup:

ar: Judul dalam bahasa Arab.

id: Judul dalam bahasa Indonesia.

en: Judul dalam bahasa Inggris.


### 4. chapter

Menunjukkan bab dalam buku yang mencakup:

ar: Bab dalam bahasa Arab.

id: Bab dalam bahasa Indonesia.

en: Bab dalam bahasa Inggris.


### 5. section

Menunjukkan bagian dalam bab yang mencakup:

ar: Bagian dalam bahasa Arab.

id: Bagian dalam bahasa Indonesia.

en: Bagian dalam bahasa Inggris.


### 6. context_before

Konteks sebelum potongan teks yang mencakup:

ar: Konteks dalam bahasa Arab.

id: Konteks dalam bahasa Indonesia.

en: Konteks dalam bahasa Inggris.


### 7. context_after

Konteks setelah potongan teks yang mencakup:

ar: Konteks dalam bahasa Arab.

id: Konteks dalam bahasa Indonesia.

en: Konteks dalam bahasa Inggris.


### 8. metadata

Informasi tambahan mengenai potongan teks, termasuk:

content_type: Jenis konten (misalnya, penjelasan hukum).

keywords: Kata kunci terkait topik.

difficulty: Tingkat kesulitan informasi.

concepts: Konsep terkait.

relevancy_score: Skor relevansi yang menunjukkan seberapa penting potongan teks tersebut.

source_language: Bahasa sumber dari potongan teks.

translation_available: Menunjukkan apakah terjemahan tersedia.

author: Nama penulis yang mencakup:

ar: Nama dalam bahasa Arab.

id: Nama dalam bahasa Indonesia.

en: Nama dalam bahasa Inggris.


publication_date: Tanggal publikasi dalam berbagai bahasa.


### 9. qa_synthetic

Bagian yang menyimpan informasi pertanyaan dan jawaban sintetis, termasuk:

question: Pertanyaan yang diajukan mengenai potongan teks.

answer: Jawaban yang sesuai untuk pertanyaan tersebut.

answer_confidence: Tingkat keyakinan terhadap jawaban yang diberikan.


### 10. cross_reference

Referensi silang ke bagian lain dari buku atau teks yang relevan, mencakup:

ar: Referensi dalam bahasa Arab.

id: Referensi dalam bahasa Indonesia.

en: Referensi dalam bahasa Inggris.


### 11. additional_context

Konteks tambahan yang dapat membantu pemahaman lebih lanjut, termasuk:

historical_context: Konteks sejarah yang menjelaskan latar belakang topik.

practical_application: Penerapan praktis dari informasi yang disajikan.


### 12. user_feedback

Masukan dari pengguna mengenai potongan teks, termasuk:

ratings: Penilaian yang diberikan oleh pengguna.

comments: Komentar yang menyertai penilaian.


### 13. foundational_ontology

Representasi konsep dasar yang berisi:

concepts: Daftar konsep yang relevan beserta definisi dan hubungan antara konsep tersebut.


### 14. knowledge_graph

Menyimpan representasi grafis dari konsep dan hubungan antar konsep, yang mencakup:

nodes: Entitas penting dengan label dan deskripsi.

edges: Hubungan antara node yang menunjukkan bagaimana konsep saling terkait.


### 15. timestamp

Waktu dan tanggal ketika potongan teks dibuat atau diperbarui, biasanya dalam format UTC.

