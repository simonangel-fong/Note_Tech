# AWS: Machine Learning

[Back](../index.md)

- [AWS: Machine Learning](#aws-machine-learning)
  - [Amazon Augmented AI (A2I)](#amazon-augmented-ai-a2i)
  - [Amazon Kendra (document search, data sources)](#amazon-kendra-document-search-data-sources)
  - [Amazon Lex (chatbot, voice+text)](#amazon-lex-chatbot-voicetext)
  - [Amazon Rekognition (image/video)](#amazon-rekognition-imagevideo)
    - [Custom Labels](#custom-labels)
    - [Content Moderation](#content-moderation)
  - [Amazon Textract (extract from image)](#amazon-textract-extract-from-image)

---

## Amazon Augmented AI (A2I)

- `Amazon Augmented AI (Amazon A2I)`
  - an AWS service that **adds human review** to machine learning **predictions** when a model **has low confidence or needs verification**.

- Human **oversight** of **Machine Learning predictions** in **production**
  - Can be your own employees, over 500,000 **contractors** from AWS, or `AWS Mechanical Turk`
  - Some **vendors** are pre-screened for confidentiality requirements
- The ML model can be built on AWS or elsewhere (SageMaker, Rekognition…)

---

## Amazon Kendra (document search, data sources)

- Fully managed **document search service** powered by **Machine Learning**
- **Extract answers** from within a document (text, pdf, HTML, PowerPoint, MS Word, FAQs…)
- **Natural language search** capabilities
- Learn from user interactions/feedback to promote **preferred results** (**Incremental Learning**)
- Ability to **manually fine-tune search** results (importance of data, freshness, custom, …)

![kendra](./img/kendra.png)

---

## Amazon Lex (chatbot, voice+text)

- **Build chatbots** quickly for your applications using **voice and text**
  - Example: a chatbot that allows your customers to order pizzas or book a hotel
- Supports **multiple languages**
- **Integration** with AWS `Lambda`, `Connect`, `Comprehend`, `Kendra`
- The bot **automatically understands the user intent** to invoke the correct Lambda function to “fulfill the intent”
- The bot will **ask for ”Slots”** (input sparameters) if necessary

---

## Amazon Rekognition (image/video)

- Find objects, people, text, scenes in **images and videos** using ML
- **Facial analysis** and **facial search** to do user verification, people counting
- Create a database of **“familiar faces”** or compare against **celebrities**
- Use cases:
  - **Labeling**
  - Content **Moderation**
  - **Text** Detection
  - **Face** Detection and Analysis (gender, age range, emotions…)
  - **Face** Search and Verification
  - **Celebrity** Recognition
  - **Pathing** (ex: for sports game analysis)

---

### Custom Labels

- Examples: **find your logo** in social media posts, **identify your products** on stores shelves
  - National Football League – NFL – uses it to find their logo in pictures
- **Label your training images** and upload them to Amazon Rekognition
- Only needs a **few hundred images** or less
- `Amazon Rekognition` creates a **custom model** on your images set
- New subsequent images will be categorized the custom way you have defined

![rekognition](./img/rekognition.png)

---

### Content Moderation

- Automatically **detect** inappropriate, unwanted, or **offensive content**
  - Example: filter out **harmful images** in social media, broadcast media, advertising…
- Bring down **human review** to 1-5% of total content volume
- Integrated with `Amazon Augmented AI (Amazon A2I)` for **human review**
- `Custom Moderation Adaptors`
  - Extends Rekognition capabilities by providing your **own labeled** set of images
  - **Enhances** the accuracy of Content Moderation or create a **specific use case** of Moderation

![rekognition_moderation](./img/rekognition_moderation.png)

---

- Content Moderation API

![rekognition_moderation](./img/rekognition_moderation_app.png)

---

## Amazon Textract (extract from image)

- **Automatically extracts** text, handwriting, and data from any **scanned documents** using AI and ML
- Extract data **from forms and tables**
- **Read and process** any type of document (PDFs, images, …)
- Use cases:
  - **Financial** Services (e.g., invoices, financial reports)
  - **Healthcare** (e.g., medical records, insurance claims)
  - **Public** Sector (e.g., tax forms, ID documents, passports)

![textract](./img/textract.png)
