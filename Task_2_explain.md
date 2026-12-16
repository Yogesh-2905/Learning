# Capstone 2 — Medical Record De-identification and Re-identification Risk Analysis
## Complete Technical Learning Guide

**Purpose:** Understand the complete project, the concepts behind it, why each technology was selected, how the implementation works, and how all the modules connect.

---

# 1. First, understand the problem we are solving

Imagine a hospital has thousands of medical records. These records contain useful information for research, such as:

- Patient age
- Diagnosis
- Medication
- Medical history
- Laboratory results
- Treatment details

Researchers may want to use this information to study diseases, treatment outcomes, medication effectiveness and other healthcare patterns.

But medical records also contain private information:

- Patient names
- Dates of birth
- Phone numbers
- Email addresses
- Addresses
- Medical record numbers
- Healthcare provider names
- Hospital or organization names

If a hospital shares these records without protecting the private information, a patient could potentially be identified.

This creates two requirements:

1. Protect the patient's identity.
2. Preserve the medical information that researchers need.

These two requirements create the central challenge of this project.

**We cannot simply delete everything from a medical record.** If we remove the diagnosis, medication and laboratory results along with the patient's name, the record becomes useless for medical research.

Therefore, we need a system that identifies sensitive information, protects it and evaluates whether the remaining information is still useful.

That is what this project does.

## 1.1 What is de-identification?

De-identification means modifying information so that a person's identity is not directly revealed.

For example:

Original:

Patient name: Aarav Parker  
MRN: SYN-0001  
Age: 50  
Diagnosis: Hypertension  
Medication: Lisinopril

After de-identification:

Patient name: PATIENT_ABC123  
MRN: MRN_XYZ456  
Age: 50  
Diagnosis: Hypertension  
Medication: Lisinopril

The private identifiers have been replaced, but the clinical information is preserved.

There are different techniques for doing this. Our project uses pseudonymization for digital text and pixel redaction for scanned images.

## 1.2 What is PHI?

PHI stands for Protected Health Information.

In this project, we use the term for information that could identify a patient in the context of medical records.

Examples:

| PHI category | Example |
|---|---|
| PERSON | Aarav Parker |
| MEDICAL_RECORD_NUMBER | SYN-0001 |
| DATE_OF_BIRTH | 12/05/1976 |
| PHONE_NUMBER | +1 (555) 1234-5678 |
| EMAIL_ADDRESS | patient12@example.test |
| ADDRESS | 123 Main Road |
| ORGANIZATION | Springfield Medical Center |
| PROVIDER | Dr. John Smith |

An important distinction:

**Not every medical term is PHI.**

For example, hypertension, diabetes, a medication name or a laboratory result is generally clinical information rather than a direct patient identifier.

Our system should protect identity without unnecessarily deleting those clinical details.

---

# 2. Overall architecture — How the complete project works

Before understanding individual libraries, understand the overall flow.

Our synthetic benchmark contains:

- 20 synthetic patients
- 20 medical PDFs
- 6 pages per PDF
- 120 pages in total
- 60 digital-text pages
- 60 image-only pages

The project separates the pages into two processing paths.

### Digital pages

These contain selectable or extractable text.

The system can read the text directly, detect PHI and replace it with pseudonyms.

### Image-only pages

These contain text as pixels inside an image.

The system cannot directly search the image like a normal text file. It first needs OCR to recognize the words and their locations.

It then identifies PHI and covers the corresponding image regions.

The overall flow is:

1. Prepare the synthetic medical-document dataset.
2. Separate development, validation and held-out patients.
3. Process digital pages using PHI detection.
4. Replace detected PHI with consistent pseudonyms.
5. Process scanned pages using OCR.
6. Detect PHI in OCR text and map detections to image coordinates.
7. Permanently redact the image regions.
8. Evaluate PHI detection, pseudonymization and image redaction.
9. Calculate re-identification risk.
10. Evaluate preservation of clinical information.
11. Combine evaluation reports.
12. Display results in a Streamlit dashboard.

The most important concept is that **digital text and scanned images require different processing methods**.

---

# 3. Dataset preparation and evaluation strategy

Before building a machine-learning or NLP system, we need data to develop and test it.

Our project uses a synthetic medical-document benchmark.

## 3.1 What is synthetic data?

Synthetic data is artificially generated data designed to resemble real-world data.

For example:

A real patient name might be replaced by an invented name. A real medical record number might be replaced by a generated identifier.

Why use synthetic data?

- We can test the system without using actual patient records.
- We can create known examples of sensitive information.
- We can create expected answers for evaluation.
- We can safely experiment with detection and redaction logic.

Synthetic data does not automatically make every file safe to publish. Ground truth, mappings and encryption keys must still be protected.

## 3.2 Dataset structure

The project README describes this benchmark:

| Property | Quantity |
|---|---:|
| Synthetic patients | 20 |
| PDFs | 20 |
| Pages per PDF | 6 |
| Total pages | 120 |
| Digital pages | 60 |
| Image-only pages | 60 |

Pages 1–3 are used for digital text processing.

Pages 4–6 are used for image-based OCR and redaction.

The dataset contains extracted text, page images, metadata, ground-truth annotations and a split manifest.

### What is ground truth?

Ground truth means the correct expected answer used to evaluate a model or system.

Suppose a medical record contains:

Patient name: Aarav Parker

The ground truth annotation might specify:

- Text: Aarav Parker
- Category: PERSON
- Start position: 14
- End position: 26

The system makes its own prediction. We compare that prediction with the ground truth to see whether it detected the correct value at the correct location.

Ground truth is important for evaluation, but it must not leak into prediction.

If a detector reads the answers before making predictions, the evaluation is no longer independent.

## 3.3 Development, validation and held-out data

The project divides patients into three groups.

| Split | Patients | Purpose |
|---|---|---|
| Development | SYN-0001 to SYN-0014 | Build and improve the implementation |
| Validation | SYN-0015 to SYN-0017 | Check the implementation |
| Held-out | SYN-0018 to SYN-0020 | Final evaluation on previously unseen patients |

Why do we need these three groups?

**Development:** This is where we build the system, inspect errors and improve the implementation.

**Validation:** This helps us check whether the improvements work on patients not used for development.

**Held-out:** This is the final test. We should not use these patients to adjust the system after seeing their answers.

This is related to the concept of data leakage.

### What is data leakage?

Data leakage happens when information that should only be used for evaluation influences the model or prediction process.

For example, suppose we know that the held-out patient has a particular medical record number and directly insert that value into our detection code.

The detector may appear perfect, but it has not learned to identify the pattern. It has simply been given information about the answer.

Our implementation attempts to avoid that problem:

- The PHI detector receives text.
- Pseudonymization receives text and detector predictions.
- Ground-truth annotations are used for scoring and auditing.
- The held-out workflow freezes important implementation settings before evaluation.

This separation is essential for trustworthy results.

---

# 4. PHI Detection — Identifying sensitive information in text

This is the first major technical module.

**Problem:** We have digital medical-record text. We need to find names, email addresses, phone numbers, medical record numbers and other identifying information.

A simple Python program could search for specific words, but medical records contain many different formats.

For example:

- Patient name: Aarav Parker
- Patient: Aarav Parker
- Date of birth: 1976-12-05
- Email: patient12@example.test

A single method may not reliably identify all these categories.

Therefore, our implementation combines Microsoft Presidio, spaCy and custom recognizers.

## 4.1 What is NLP?

NLP stands for Natural Language Processing.

It is a field of artificial intelligence that enables computers to process and analyse human language.

Examples of NLP tasks:

- Identifying names
- Extracting dates
- Classifying text
- Detecting entities
- Understanding sentence structure
- Extracting important information from documents

Our PHI detection module is an NLP-based information extraction system.

## 4.2 What is Named Entity Recognition?

Named Entity Recognition, or NER, identifies meaningful entities in text.

Example:

"Dr. John Smith treated Aarav Parker for hypertension."

An NER system might identify:

- Dr. John Smith → Person or provider
- Aarav Parker → Person
- Hypertension → Disease

But our project has an important distinction.

The PHI detector should identify private identifiers. A disease name is a clinical entity, not automatically PHI.

This is why the project keeps clinical NER as a separate signal.

## 4.3 Microsoft Presidio

Presidio is an open-source framework for detecting and anonymizing sensitive information.

In our implementation, we use the Presidio Analyzer component.

The main purpose is to analyse text and return possible sensitive entities.

Conceptually:

Input:

"Patient name: Aarav Parker. Email: patient12@example.test."

Presidio analyses the text and may return:

- Entity category
- Detected text
- Start character position
- End character position
- Confidence score
- Recognizer information

Why use Presidio?

It provides an existing framework for combining multiple recognizers rather than requiring us to build every detection method from scratch.

Our implementation creates an `AnalyzerEngine` and a `RecognizerRegistry`.

The registry is where the system gets its available recognizers.

We first load predefined recognizers and then register our custom recognizers.

## 4.4 What is spaCy?

spaCy is a Python NLP library.

It provides language-processing components such as:

- Tokenization
- Linguistic processing
- Named Entity Recognition
- Text processing pipelines

Our project configures Presidio to use spaCy's English model, `en_core_web_sm`.

Why?

Presidio needs an NLP engine to help identify entities that depend on language context.

The generic spaCy model is not perfect for medical documents. It may make broad or incorrect guesses.

Our implementation therefore filters some generic spaCy predictions for PERSON, ORGANIZATION and PROVIDER categories, while keeping the other configured detection methods active.

This is an example of combining an existing NLP model with domain-specific rules.

## 4.5 Custom recognizers and Regular Expressions

What happens if the default recognizers fail to identify our synthetic medical record number?

Example:

SYN-0001

We know that the benchmark uses a specific pattern.

We can write a regular expression to identify it.

A regular expression, or regex, is a pattern used to search for text that follows a particular format.

Examples:

- `SYN-\d{4}` matches a synthetic medical record number.
- An email pattern identifies strings that resemble email addresses.
- A phone pattern identifies specific phone-number formats.
- A date pattern identifies supported date formats.

Our project implements a `ContextPatternRecognizer`.

It extends Presidio's `EntityRecognizer`.

The recognizer:

1. Receives the text.
2. Checks its configured patterns.
3. Finds matching text.
4. Extracts the actual value.
5. Returns the entity category and character positions.
6. Assigns the configured confidence score.

Why use a custom recognizer instead of only Presidio's default recognizers?

Because our synthetic dataset contains specific formatting patterns. Custom recognizers let us support those formats explicitly.

An important limitation: these regex patterns are tailored to this benchmark. They are not a universal solution for every real hospital's records.

## 4.6 What is confidence score?

A confidence score indicates how strongly a recognizer supports a detection.

For example:

PERSON: Aarav Parker  
Confidence: 0.96

A score of 0.96 indicates a high-confidence prediction according to the recognizer's scoring scheme.

It does not mean there is a scientifically calibrated 96% probability that the prediction is correct.

Confidence scores from different recognizers are not necessarily directly comparable.

## 4.7 Clinical NER using Transformers

Our project also contains `clinical_ner.py`.

It uses a biomedical NER model:

`d4data/biomedical-ner-all`

The model is loaded through Hugging Face Transformers.

The implementation uses:

- `AutoTokenizer`
- `AutoModelForTokenClassification`
- `pipeline`

### What is a tokenizer?

A tokenizer converts text into tokens that a model can process.

### What is a token classification model?

A token classification model predicts labels for individual tokens or groups of tokens.

For example, it can identify clinical entities such as diseases, medications or other biomedical concepts.

### Why is it used separately?

The project comments explain that diseases, medications and laboratory concepts are not PHI categories in the digital ground truth.

Therefore, clinical NER is retained as a separate output called `clinical_entities`.

The PHI pseudonymization process uses the PHI detections, not every clinical entity.

One implementation detail: the model is loaded with `local_files_only=True`. That means it expects the model files to be available locally rather than downloading them during execution.

The clinical NER pipeline is configured to run on CPU with `device=-1`.

## 4.8 Combining detections and resolving overlaps

Suppose two recognizers identify the same value.

For example:

Recognizer A identifies characters 10–22 as PERSON.

Recognizer B identifies characters 10–22 as PERSON.

We should not return the same entity twice.

Another problem occurs when two detections overlap.

For example:

- Candidate A: characters 10–22
- Candidate B: characters 10–30

The system needs a rule to decide which candidate to retain.

Our `PHIDetector` implements a merge function.

It:

1. Groups identical detections by start, end and category.
2. Combines their recognizer sources.
3. Keeps the strongest confidence for an identical detection.
4. Sorts candidates by position and span length.
5. Resolves overlapping candidates using span length and confidence.
6. Returns the final detections in text order.

Why is this important?

Because pseudonymization depends on character positions. Duplicate or overlapping replacements can corrupt the output.

## 4.9 What does the detector return?

Conceptually, it returns a structure like:

- `detections`
  - text
  - category
  - start
  - end
  - confidence
  - sources
- `clinical_entities`
  - text
  - label
  - start
  - end
  - score

This output becomes the input to later modules.

### PHI detection in simple terms

We want to find private information in a document.

We use Presidio as the detection framework, spaCy as its NLP engine, custom regex recognizers for benchmark-specific patterns, and a separate biomedical NER model for clinical entities.

We combine the PHI detections, resolve duplicates and overlaps, and return structured results with character positions.

---

# 5. PHI Detection Evaluation — How do we know it works?

Building a detector is not enough. We need to measure its performance.

Our project evaluates predictions against ground-truth annotations.

It uses three important metrics:

- Precision
- Recall
- F2-score

## 5.1 True Positive, False Positive and False Negative

Suppose the ground truth contains 10 PHI entities.

Our detector identifies 10 entities.

However:

- 9 are correct.
- 1 is an incorrect detection.
- 1 actual PHI entity was missed.

Then:

**True Positive (TP):** Correctly detected PHI.

**False Positive (FP):** Something detected as PHI when it should not have been.

**False Negative (FN):** Actual PHI that the detector failed to identify.

In our project, a prediction is compared using its category, start position and end position.

That means identifying the right word at the wrong character position may still count as incorrect.

## 5.2 Precision

Precision answers:

"Of everything the detector identified as PHI, how much was correct?"

Formula:

Precision = TP / (TP + FP)

High precision means fewer false alarms.

## 5.3 Recall

Recall answers:

"Of all the actual PHI present, how much did the detector find?"

Formula:

Recall = TP / (TP + FN)

High recall means fewer missed identifiers.

In healthcare privacy, missed PHI can be especially serious because it may leave private information exposed.

## 5.4 F2-score

F2 combines precision and recall but gives more weight to recall.

Formula:

F2 = 5 × Precision × Recall / (4 × Precision + Recall)

Why F2 rather than ordinary F1?

F1 gives equal importance to precision and recall.

F2 places more emphasis on recall.

Our project is concerned with detecting as much PHI as possible, so recall receives greater importance.

## 5.5 Why evaluate by category?

Overall precision and recall can hide problems.

For example, the system might identify every email correctly but miss many addresses.

Therefore, our evaluation also calculates metrics for each PHI category.

The result is a more detailed understanding of the detector.

---

# 6. Consistent Pseudonymization — Protecting identity while preserving relationships

Now we have a detector that identifies PHI.

The next question:

What should we do with the identified information?

We could simply delete it, but that would lose useful relationships across documents.

For example, the same patient may appear on three different pages.

If we replace the patient's name differently on every page, it becomes difficult to understand that all three pages belong to the same patient.

This is why we use consistent pseudonymization.

## 6.1 What is pseudonymization?

Pseudonymization means replacing identifying values with artificial identifiers called pseudonyms.

Example:

Original:

Aarav Parker

Pseudonym:

<PATIENT_ABC123>

The original identity is not shown in the de-identified text.

However, an authorized mapping can connect the pseudonym to the original value.

This is different from simply deleting information.

## 6.2 Why consistency matters

Suppose the original name appears five times.

Without consistency:

- First occurrence → PATIENT_001
- Second occurrence → PATIENT_002
- Third occurrence → PATIENT_003

The same patient now appears to be three different people.

With consistent pseudonymization:

- First occurrence → PATIENT_ABC123
- Second occurrence → PATIENT_ABC123
- Third occurrence → PATIENT_ABC123

The relationship is preserved without displaying the original name.

## 6.3 How our project loads input text

The `ExtractedTextInputs` class reads the dataset's `split_manifest.json`.

This file identifies which patient belongs to each split.

For the digital pseudonymization process, the class reads pages 1, 2 and 3 from the extracted-text directory.

Important:

This input loader does not read ground-truth annotations.

It uses the split manifest and extracted text.

That is important because the pseudonymizer should receive the actual text, not the answers from the annotation file.

## 6.4 What is a mapping?

A mapping is a relationship between an original value and its pseudonym.

Example:

| Category | Original | Pseudonym |
|---|---|---|
| PERSON | Aarav Parker | PATIENT_ABC123 |
| MEDICAL_RECORD_NUMBER | SYN-0001 | MRN_XYZ456 |
| EMAIL_ADDRESS | patient12@example.test | EMAIL_PQR789 |

The mapping allows the system to produce the same pseudonym whenever the same original value appears again.

## 6.5 How the project generates pseudonyms

Our implementation uses:

- Python
- HMAC
- SHA-256
- Fernet encryption

Let's understand why.

### What is hashing?

Hashing converts input data into a fixed-length representation.

For example, a string is passed into a hash function, which produces a digest.

SHA-256 is a cryptographic hash function.

It produces a 256-bit digest.

However, ordinary hashing is not encryption.

Hashing is designed to be one-way. You cannot normally reverse a hash to retrieve the original text.

### What is HMAC?

HMAC means Hash-based Message Authentication Code.

It combines a cryptographic hash function with a secret key.

Our code uses:

`hmac.new(key, message, hashlib.sha256)`

The result is used to generate a deterministic pseudonym.

Why HMAC?

Because the same category and original value, combined with the same secret key, produce the same digest.

That gives us consistent pseudonyms.

The project includes the entity category in the mapping key. This prevents the same original text in different categories from automatically sharing the same mapping entry.

### What is SHA-256 doing here?

SHA-256 is the hash algorithm used inside HMAC.

It is not being used to encrypt the original text.

The generated digest is shortened and converted into an identifier.

The pseudonym is then given a category prefix such as:

- PATIENT
- MRN
- PHONE
- EMAIL
- DOB
- ADDRESS
- FACILITY
- PROVIDER

This makes the pseudonym easier to understand.

## 6.6 What is encryption?

Encryption converts readable data into protected data using a cryptographic key.

Unlike hashing, encryption is designed to be reversible by someone who has the correct key.

Our mapping file contains the original-value-to-pseudonym relationships.

We do not want this mapping stored as ordinary readable JSON.

Therefore, the project uses Fernet encryption from the Python `cryptography` library.

### What is Fernet?

Fernet is a symmetric authenticated encryption mechanism.

Symmetric means the same secret key is used for encryption and decryption.

Authenticated encryption means the encrypted data is also protected against undetected modification.

Our code:

1. Creates or loads a Fernet key.
2. Serializes the mapping into JSON.
3. Encrypts the JSON.
4. Saves the encrypted result to a `.enc` file.

The key is stored separately from the encrypted mapping.

This is important because storing both the encrypted mapping and its key together would weaken the separation.

The project places the authorized key outside the project repository.

**Important:** Anyone who obtains both the encrypted mapping and its key may be able to recover the original values. Both must be protected.

## 6.7 How the Pseudonymizer works

The `Pseudonymizer` class connects PHI detection with the encrypted mapping.

The process is:

1. Receive original text.
2. Call the PHI detector.
3. Receive detected entities.
4. For every entity, ask the mapping for a pseudonym.
5. Build a replacement record.
6. Replace the original text with the pseudonym.
7. Save the mapping when processing is complete.

One important implementation detail is that replacements are applied from right to left.

### Why replace from right to left?

Imagine this text:

"Aarav Parker visited Aarav Parker."

Suppose the first occurrence starts at character 0 and the second at character 21.

If we replace the first occurrence with a longer pseudonym, the second occurrence's character position changes.

The original offsets would no longer be correct.

By replacing the last occurrence first, earlier character positions remain unchanged.

This is a common technique when editing text using character offsets.

## 6.8 What is round-trip accuracy?

Round-trip means:

Original text → Pseudonymized text → Restored original text.

Example:

Original:

Patient name: Aarav Parker.

Pseudonymized:

Patient name: <PATIENT_ABC123>.

Authorized restoration:

Patient name: Aarav Parker.

Our project checks whether the restored text exactly matches the original text.

Round-trip accuracy is calculated as the proportion of processed pages restored exactly.

A score of 1.0 means 100% of the tested pages were restored successfully.

This is an important test of mapping consistency and reversibility.

### Pseudonymization in simple terms

We want to replace private values without destroying the relationship between repeated appearances of the same patient.

We use detector outputs to identify the values, an HMAC-based method to generate consistent pseudonyms, Fernet to protect the mapping, and right-to-left text replacement to preserve character offsets.

---

# 7. OCR — Reading text from scanned medical documents

Digital text and scanned images are different.

In a digital PDF, text may be stored as selectable text.

In a scanned PDF, the page may simply be an image.

Imagine taking a photograph of a medical report.

The computer sees pixels, not actual words.

To identify PHI in that image, we first need OCR.

## 7.1 What is OCR?

OCR stands for Optical Character Recognition.

OCR converts text visible inside an image into machine-readable text.

For example, an image contains:

Patient name: Aarav Parker

OCR produces text resembling:

"Patient name: Aarav Parker"

But OCR also needs to identify where that text is located in the image.

This is important because our final objective is to cover the original PHI region.

## 7.2 EasyOCR

Our main image-redaction OCR implementation uses EasyOCR.

EasyOCR is a Python OCR library.

It can recognize text in images and return:

- Recognized text
- Bounding-box coordinates
- Confidence score

### What is a bounding box?

A bounding box is a rectangular region around detected text.

It is usually represented by coordinates.

For example:

(x1, y1, x2, y2)

Where:

- x1 = left coordinate
- y1 = top coordinate
- x2 = right coordinate
- y2 = bottom coordinate

These coordinates identify the location of the recognized text.

Why do we need them?

Because identifying a patient's name is not enough. We must also know exactly where the name appears in the image.

## 7.3 OCR text and word-level mapping

Our implementation creates two data structures:

`OCRWord`

It stores:

- Recognized word
- Raw OCR text
- Start position
- End position
- Bounding box
- Confidence

`OCRDocument`

It stores:

- Combined OCR text
- All OCR words
- Original image width
- Original image height

Why store character positions as well as image coordinates?

Because our PHI detector works on text.

The OCR system gives us text and coordinates.

The detector identifies PHI character positions.

We need to connect those character positions back to the corresponding OCR words and their image boxes.

This is the bridge between NLP and image processing.

## 7.4 OCR normalization

OCR is not perfect.

For example, OCR may confuse:

- 0 with O
- 9 with g
- A dot with a space
- A colon with a dot

Our code contains a few narrowly targeted normalization rules for the synthetic benchmark.

For example, a synthetic medical record number might be recognized as:

SYN-000g

The normalization method corrects the known confusion to:

SYN-0009

The important point is that the correction is restricted to the expected synthetic MRN pattern.

We should not globally replace every letter O with zero because that could corrupt ordinary words.

This is an example of controlled OCR post-processing.

---

# 8. Connecting OCR with PHI Detection

Now we have:

1. OCR text.
2. OCR word coordinates.
3. A PHI detector that works on text.

The next challenge is to connect them.

Our implementation uses `OCRPHIDetector`.

Its purpose is to bridge the existing PHI detector and the OCR output.

## 8.1 First, detect PHI in OCR text

The OCR text is passed to the existing PHI detector.

For example:

"Patient name: Aarav Parker"

The detector identifies:

PERSON → Aarav Parker

It also returns character positions.

## 8.2 Then, match character positions with OCR words

Suppose the detected PHI occupies character positions 14–26.

The OCR document contains individual words, each with its own start and end positions.

The adapter checks which OCR words overlap the PHI character range.

It then collects their bounding boxes.

## 8.3 What is bounding-box union?

Suppose the OCR engine recognizes a two-word name as two separate words.

Word 1:

Aarav → box A

Word 2:

Parker → box B

We need one rectangle that covers both words.

The adapter calculates the outer boundary containing both boxes.

This is called a bounding-box union.

The resulting box covers the complete name.

## 8.4 Why does the project contain layout-aware recovery?

OCR can sometimes split or rearrange words.

For example, a form might contain:

Patient name: Aarav Parker

But OCR could separate the label and value unexpectedly.

Our adapter contains layout-aware recovery rules.

It looks for generic labels such as:

- name:
- patient:
- address:
- clinician:
- provider:
- date:

It then checks words to the right of the label that appear on approximately the same row.

It uses their coordinates to reconstruct possible values and their bounding boxes.

This is a rule-based recovery method.

It does not use ground-truth annotations to make predictions.

The method is useful for the benchmark's known layouts, but it should not be assumed to work on every possible medical-document design.

## 8.5 Why are dates handled separately?

The digital PHI detector has a defined set of categories.

Image pages also contain encounter or collection dates.

The OCR adapter therefore adds specific date-detection rules for labels such as:

- Collected:
- Date:

These dates are handled as image-side candidates.

The adapter also includes a narrowly targeted recovery pattern for synthetic email addresses when OCR splits the dot in the domain.

This illustrates an important engineering lesson:

A working NLP detector may need additional OCR-specific logic because OCR introduces recognition errors that do not exist in clean digital text.

---

# 9. Permanent Image Redaction

Now the system knows:

- Which words are PHI.
- Where those words are located.
- Which image region must be covered.

The next step is to remove the visible information.

Our implementation uses Pillow.

## 9.1 What is Pillow?

Pillow is a Python image-processing library.

It can:

- Open images
- Convert image formats
- Read image dimensions
- Draw shapes
- Modify pixels
- Save images

Our redaction code uses:

- `Image.open()`
- `convert("RGB")`
- `ImageDraw.Draw()`
- `draw.rectangle()`
- `image.save()`

## 9.2 What is pixel redaction?

Pixel redaction means modifying the actual image pixels so that the original information is no longer visible.

For each PHI bounding box:

1. Read the bounding-box coordinates.
2. Expand the box by three pixels on each side.
3. Keep the coordinates within the image boundaries.
4. Draw a black rectangle over the region.
5. Save the modified image.

Why add three pixels of padding?

OCR boxes may not perfectly cover every edge of a printed character.

A small amount of padding helps prevent parts of the sensitive text from remaining visible.

However, more padding also increases the chance of covering nearby non-PHI text.

That creates a balance between privacy and utility.

## 9.3 Why preserve original image dimensions?

The redaction should not change the overall page size or layout.

Our implementation creates the redacted image using the original dimensions.

This makes it easier to rebuild the pages into PDFs without changing the page geometry.

## 9.4 What is the difference between masking and permanent redaction?

A visual black rectangle placed over text in a document is not necessarily secure.

If the original text still exists underneath the rectangle as a separate PDF text layer, someone might be able to extract it.

Our implementation modifies the image pixels and then creates image-only PDFs from the redacted images.

This is stronger than simply placing a visual overlay on top of selectable text.

However, secure document handling still requires checking metadata, embedded attachments, alternate layers and the original source files.

The original documents are retained as restricted inputs rather than being overwritten.

## 9.5 PyMuPDF

Our image-redaction module uses PyMuPDF through:

`import fitz`

PyMuPDF is a Python library for working with PDF documents.

In this project, it is used to create new PDFs.

The process:

1. Open or create a PDF document.
2. Create a page with the required width and height.
3. Insert the redacted PNG.
4. Save the resulting PDF.

The output contains the redacted page images.

### Why use PyMuPDF and Pillow together?

Pillow modifies the actual image pixels.

PyMuPDF creates the PDF that contains those modified images.

They perform different jobs.

---

# 10. Independent Image-Redaction Auditing

After redaction, we need to check whether PHI remains visible.

It would be a mistake to assume that the redaction worked simply because black rectangles were drawn.

We need a separate audit.

## 10.1 What is an independent audit?

An independent audit checks the output using a verification method separate from the operation that produced it.

Our project contains two audit paths.

### EasyOCR-based audit

The `RedactionAuditor` class can run OCR on redacted images and compare the recognized text against protected ground-truth values.

### RapidOCR-based audit

The `RapidRedactionAuditor` uses RapidOCR to independently read the redacted PNGs.

It compares the recognized text against expected PHI values and calculates residual occurrences.

Why use RapidOCR?

It provides an additional OCR engine rather than relying only on the same engine used to perform the redaction.

This helps identify possible failures that the primary OCR engine might miss.

## 10.2 What is residual PHI?

Residual PHI means sensitive information that remains visible or recognizable after redaction.

For example:

Expected PHI occurrences: 57

Residual occurrences: 0

Residual rate:

Residual rate = Residual occurrences / Expected PHI occurrences

In this example:

0 / 57 = 0

The audit reports no detected residual PHI occurrences.

This is a strong result for the benchmark, but it does not prove that every possible OCR engine or human reviewer would find no remaining information.

## 10.3 What is over-redaction?

Over-redaction happens when we cover information that is not PHI.

For example, if the system identifies a patient name but the bounding box also covers part of the diagnosis, we have damaged useful clinical information.

The project includes additional image precision and over-redaction audits.

One important limitation from the release-readiness report:

The clinical over-redaction measurement is based on an OCR-word proxy. It is not a complete independent assessment of every possible form of clinical information loss.

---

# 11. Privacy-Risk Analysis — Why removing names is not enough

Now we move to another important concept.

Suppose we remove:

- Name
- Phone number
- Email
- Medical record number

Can we guarantee that nobody can identify the patient?

No.

Why?

Because several non-direct identifiers can be combined.

For example:

- Age: 83
- Gender: Female
- Hospital: A very small facility
- Admission month: A particular month

Even without a name, this combination may identify one individual.

These attributes are called quasi-identifiers.

## 11.1 What are direct identifiers?

Direct identifiers can identify a person more directly.

Examples:

- Name
- Phone number
- Email address
- Medical record number

## 11.2 What are quasi-identifiers?

Quasi-identifiers are attributes that may not identify someone individually but can help identify someone when combined.

Examples:

- Age
- Gender
- Admission date
- Location
- Hospital
- Postal code

Our risk-analysis module evaluates the combination of selected quasi-identifiers.

## 11.3 What is k-anonymity?

k-anonymity is a privacy model that measures how many records share the same quasi-identifier combination.

Suppose we have five records:

| Patient | Age | Gender |
|---|---:|---|
| A | 40 | Female |
| B | 40 | Female |
| C | 40 | Female |
| D | 50 | Male |
| E | 50 | Male |

The first three records share one combination.

The last two share another combination.

The group sizes are:

- 3
- 2

The minimum group size is 2.

Therefore:

k = 2

This means every record is indistinguishable from at least one other record based on these selected attributes.

A higher k generally provides more protection against identification through those attributes.

## 11.4 What is an equivalence class?

An equivalence class is a group of records that share the same quasi-identifier combination.

For example:

Age = 40  
Gender = Female

All records with that combination belong to the same equivalence class.

Our code uses Python's `Counter` to count how many records belong to each class.

It then calculates:

- Number of records
- Number of distinct equivalence classes
- Minimum class size
- Mean class size
- Number of classes smaller than five
- Class-size histogram

The smallest class determines the minimum k value.

## 11.5 Generalization and suppression

There are two important privacy techniques.

**Generalization:** Replace a specific value with a broader value.

Example:

Age 43 → Age band 40–49

**Suppression:** Remove or hide an attribute.

Example:

Hospital = Springfield Medical Center → Hospital = *

Our risk-analysis code uses a suppression-based mitigation.

An important implementation detail:

Although the report describes the before attributes and generalized attributes, the actual `_keys()` function returns wildcard values for all three after-mitigation quasi-identifiers.

That means the after-mitigation records are grouped together for this calculation.

We should describe this accurately rather than saying the implementation performs detailed age-band and quarter generalization when the actual code suppresses those attributes.

## 11.6 What is a linkage attack?

A linkage attack attempts to connect a de-identified record to information from another source.

For example:

A public dataset contains:

- Age
- Gender
- Admission month
- Hospital

An attacker may compare those attributes with a de-identified medical record.

If the combination uniquely matches one record, the attacker may identify the person.

Our project simulates a simplified linkage attack.

The code counts a quasi-identifier group as a successful linkage when its size is exactly one.

It calculates the proportion of records in singleton groups.

This is a simplified simulation, not a complete real-world attacker model.

## 11.7 Important held-out result

The project target is:

k >= 5

But the held-out dataset contains only three patients.

Even if all three patients are placed into one equivalence class, the maximum possible k is three.

The final held-out result is:

k = 3

This target is unmet.

The implementation reports this honestly.

The linkage success rate after mitigation is reported as 0%, but that does not mean all real-world re-identification attacks are impossible.

### Risk analysis in simple terms

Removing direct identifiers is not enough.

We also check whether combinations of remaining attributes could identify a person.

We use quasi-identifiers, equivalence classes, k-anonymity and a simplified linkage-attack simulation to measure that risk.

---

# 12. Clinical Utility Evaluation — Did we destroy useful medical information?

Privacy is only one side of the problem.

Imagine we remove all patient information, but accidentally remove the diagnosis and medication as well.

The result may be private, but it is not useful for research.

We therefore need to measure clinical utility.

## 12.1 What is utility?

Utility means how useful the processed data remains for its intended purpose.

For our project, the purpose is to preserve selected clinical information after de-identification.

The utility module evaluates five fields:

1. Diagnosis
2. Medication
3. Medical history
4. Laboratory test
5. Laboratory result

## 12.2 How does our implementation work?

The code uses Pandas to load the patient metadata CSV.

Pandas is a Python data-analysis library.

It is useful for working with structured data such as CSV files and tables.

The evaluation:

1. Loads the patient metadata.
2. Selects the requested split.
3. Reads each patient's pseudonymized digital text.
4. Normalizes the text.
5. Checks whether the expected clinical field appears in the processed text.
6. Calculates a preservation score for each field.
7. Calculates the overall clinical utility score.

## 12.3 What is text normalization?

Text normalization makes text more consistent before comparison.

Our code:

- Converts text to lowercase.
- Replaces repeated whitespace with a single space.
- Removes leading and trailing whitespace.

Why?

Because these two strings should be treated as equivalent:

"Hypertension"

" hypertension "

Normalization avoids counting harmless formatting differences as failures.

## 12.4 Clinical utility score

The implementation calculates a presence score for each clinical field.

For example:

| Field | Preservation score |
|---|---:|
| Diagnosis | 1.00 |
| Medication | 1.00 |
| Medical history | 1.00 |
| Laboratory test | 1.00 |
| Laboratory result | 1.00 |

The overall score is the average of the five field scores.

If all five fields are preserved:

Clinical utility = 1.00

Utility loss:

Utility loss = (1 - Clinical utility) × 100

Therefore:

(1 - 1.00) × 100 = 0 percentage points

## 12.5 Important limitation

This is an exact normalized presence check.

It does not prove that the complete clinical meaning of a medical record is preserved.

For example, it does not fully evaluate:

- Whether sentences still make sense.
- Whether clinical relationships are preserved.
- Whether a laboratory result is associated with the correct test.
- Whether all clinical details remain useful.
- Whether scanned image pages retain all important information.

Therefore, the score should be described as the project's selected-field clinical-preservation measure, not a complete clinical-quality evaluation.

---

# 13. Unified Evaluation — Combining all results

At this stage, we have separate evaluation outputs.

For example:

- PHI detection metrics
- Pseudonymization results
- Image-redaction residual results
- Risk-analysis results
- Clinical utility results

If we keep all these results separately, it becomes difficult to understand the complete project performance.

Therefore, we combine them.

## 13.1 What is JSON?

JSON stands for JavaScript Object Notation.

It is a structured format used to store and exchange data.

Example:

{
  "precision": 1.0,
  "recall": 1.0,
  "f2": 1.0
}

Why use JSON?

Because Python can easily read and write it, and the same structure can be consumed by a dashboard.

## 13.2 Evaluation aggregation

The project contains:

`src/evaluation.py`

It loads the reports for development, validation and held-out evaluation and combines them into a structured result.

The authoritative dashboard loader is in:

`src/dashboard.py`

It loads:

`artifacts/reports/final_evaluation_summary.json`

It checks that the required sections exist:

- development
- validation
- held_out
- held_out_target_assessment

It also loads the development-plus-validation risk report when available.

Why have a unified report?

Because the dashboard should display the same completed evaluation results consistently rather than independently recalculating the metrics.

## 13.3 What is an authoritative report?

An authoritative report is the designated source of truth for the displayed results.

Our dashboard uses the final summary file as its main source.

This avoids accidentally displaying an older intermediate report.

The project had an earlier report-loading issue, which was addressed by changing the dashboard to use the completed final summary.

---

# 14. Streamlit Dashboard — Showing the project results

Now we have the processing modules and evaluation reports.

But how can someone view and interact with the results?

We use Streamlit.

## 14.1 What is Streamlit?

Streamlit is a Python framework for building interactive data applications.

It allows us to create an interface using Python without building a complete frontend using HTML, CSS and JavaScript.

We can create:

- Text input areas
- Buttons
- Tables
- Metrics
- Charts
- Expandable sections
- Dashboards

## 14.2 What does our application do?

The main entry point is:

`app.py`

It has two main functions.

### Function 1: PHI detection demonstration

The user enters synthetic or already de-identified text.

When the Detect PHI button is clicked:

1. The application sends the text to `PHIDetector`.
2. The detector returns identified entities.
3. Streamlit displays the category, text, start, end and confidence.
4. The application creates a masked preview by replacing detected spans with their category labels.

This is a demonstration of the PHI detector.

It is not the complete production pseudonymization workflow because it does not use the private encrypted mapping.

### Function 2: Evaluation dashboard

The application loads the authoritative final evaluation report.

It displays the results for:

- Development
- Validation
- Held-out

The metrics include:

- PHI precision
- PHI recall
- PHI F2
- Expected image PHI
- Image residuals
- Image residual rate
- Pseudonym replacement count
- Round-trip accuracy
- k-anonymity
- Linkage success
- Clinical utility
- Utility loss

It also displays warnings for unmet held-out targets.

An expandable technical-details section shows the raw metric-only JSON.

## 14.3 Why does the dashboard avoid private files?

The application is designed to display metric-only evaluation reports.

It does not load:

- Original medical PDFs
- Ground-truth annotations
- Private mappings
- Encryption keys
- Private OCR outputs

It also warns users to enter only synthetic or already de-identified text.

This is an important privacy design decision.

A dashboard should not expose sensitive intermediate files simply because it needs to display evaluation metrics.

---

# 15. Testing — How do we check that the code works?

Writing code is not enough.

We need tests to verify that the important functions behave as expected.

Our project contains automated tests using Python's `unittest` framework and a small pytest-compatible test.

## 15.1 What is unit testing?

Unit testing means testing individual pieces of code independently.

For example:

- Does the detector return character positions?
- Does pseudonymization replace repeated names consistently?
- Does encryption and restoration work?
- Does image redaction actually change pixels?
- Does the risk calculation return the expected minimum k?
- Does the dashboard load the required sections?

Each test checks a specific behaviour.

## 15.2 Why use fake or mock components?

Some tests should not depend on a real OCR model or a complete dataset.

For example, to test whether the redactor draws a black rectangle, we do not need to run EasyOCR.

We can provide a fake OCR reader and a fake detection result.

This isolates the behaviour we want to test.

It makes the test faster and more predictable.

## 15.3 Examples from the project

### PHI detection tests

Check that:

- The development loader excludes validation and held-out patients.
- Detections contain correct character offsets.
- The detector returns expected metric fields.

### Pseudonymization tests

Check that:

- Repeated original values receive the same pseudonym.
- The encrypted mapping can be saved and reloaded.
- Authorized restoration returns the original text.
- Detector predictions are the input to pseudonymization.

### Image-redaction tests

Check that:

- OCR normalization corrects the specific synthetic MRN confusion.
- The redacted pixel becomes black.
- The original source image remains unchanged.
- Image dimensions remain the same.

### Release-readiness tests

Check that:

- Bounding-box unions work.
- Risk statistics are calculated correctly.
- Clinical fields are preserved.
- Unified reports contain separate splits.
- The dashboard loads the expected report sections.
- The held-out k-anonymity target is correctly identified as unmet.

## 15.4 What is regression testing?

Regression testing checks that a new code change has not broken previously working functionality.

For example:

We fix an OCR email-recognition problem.

After the fix, we should check that:

- Email detection works.
- Name detection still works.
- Image redaction still works.
- Pseudonymization still works.
- Evaluation reports still work.

This is why automated tests are useful after code changes.

---

# 16. Python Libraries Used — What each one contributes

Here is the complete technology map.

| Library or technology | Why it is used |
|---|---|
| Presidio Analyzer | Detect sensitive entities in text |
| spaCy | NLP processing engine used by Presidio |
| Transformers | Load the biomedical NER model |
| PyTorch | Model execution framework used by Transformers |
| Regular Expressions (`re`) | Match known PHI formats |
| EasyOCR | Recognize text and coordinates in scanned images |
| RapidOCR | Independent OCR-based redaction audit |
| Pillow | Open, modify and save images |
| PyMuPDF (`fitz`) | Create PDF documents containing redacted images |
| Cryptography / Fernet | Encrypt the original-to-pseudonym mapping |
| HMAC / SHA-256 | Generate deterministic keyed pseudonym identifiers |
| Pandas | Read and analyse structured CSV data |
| JSON | Store predictions, metadata and evaluation reports |
| Streamlit | Build the local interactive dashboard |
| unittest | Automated testing |
| pytest | Run pytest-compatible tests |

## 16.1 What is a dependency?

A dependency is a library or package that our project needs to run.

The `requirements.txt` file lists the main Python dependencies and their version constraints.

Why is this useful?

Suppose another developer downloads the project.

They need to know which libraries to install.

The requirements file gives them a starting point for recreating the environment.

The project also requires the spaCy English model, which is installed separately.

---

# 17. Understanding the important project folders and files

The project is divided into scripts, source modules, tests, documentation and generated artifacts.

## Root-level files

### `app.py`

Starts the Streamlit application.

### `requirements.txt`

Lists the Python dependencies.

### `README.md`

Documents the project, architecture, implementation and evaluation results.

### `generate_capstone2_dataset.py`

Provides the dataset-generation/repair entry point by delegating to the validation and repair implementation.

### `repair_capstone2_dataset.py`

Contains the more detailed synthetic dataset repair and validation logic.

### `run_phi_detection.py`

Runs PHI detection for development or validation and writes metrics and private predictions.

### `run_pseudonymization.py`

Runs the digital text pseudonymization workflow.

### `run_image_redaction.py`

Runs OCR-based image redaction.

### `run_risk_analysis.py`

Runs the development-plus-validation risk analysis.

### `run_utility_evaluation.py`

Runs clinical utility evaluation.

### `run_held_out_evaluation.py`

Runs the frozen final held-out workflow.

### `run_final_summary.py`

Combines completed reports and assesses held-out targets.

### `run_release_audit_report.py`

Creates the release-readiness audit report.

## `src/phi_detection/`

Contains:

- `detector.py`
- `recognizers.py`
- `clinical_ner.py`
- `dataset.py`
- `evaluate.py`

This module is responsible for identifying PHI and evaluating predictions.

## `src/pseudonymization/`

Contains:

- `input_data.py`
- `mapping.py`
- `pseudonymizer.py`

This module handles digital text input, consistent pseudonyms and encrypted mapping.

## `src/image_redaction/`

Contains:

- `ocr.py`
- `detector_adapter.py`
- `redactor.py`
- `audit.py`
- `rapid_audit.py`

This module handles OCR, PHI-to-image-coordinate matching, pixel redaction and image auditing.

## `src/risk_analysis/`

Contains the quasi-identifier, k-anonymity and linkage analysis.

## `src/utility_evaluation/`

Contains the clinical field-preservation evaluation.

## `tests/`

Contains automated tests for the important project behaviours.

## `docs/`

Contains project documentation and the architecture image.

## `artifacts/`

Contains generated results.

The private artifacts and evaluation reports are deliberately excluded from the Git repository using `.gitignore`.

---

# 18. Held-Out Evaluation — Understanding the final results

The held-out evaluation is especially important because it tells us how the frozen implementation performed on patients not used for development.

The README reports the following:

| Metric | Development | Validation | Held-out |
|---|---:|---:|---:|
| PHI Precision | 1.00 | 1.00 | 1.00 |
| PHI Recall | 1.00 | 1.00 | 1.00 |
| PHI F2 | 1.00 | 1.00 | 1.00 |
| Expected image PHI | 266 | 57 | 57 |
| Image residuals | 0 | 0 | 0 |
| Image residual rate | 0.000 | 0.000 | 0.000 |
| Pseudonym replacements | 224 | 48 | 48 |
| Round-trip accuracy | 100% | 100% | 100% |
| Clinical utility | 1.00 | 1.00 | 1.00 |
| Utility loss | 0 points | 0 points | 0 points |

These are the results recorded in the project README and final-report implementation. They are not a new independent execution performed while preparing this guide.

## 18.1 What do the results tell us?

### PHI detection

The reported precision, recall and F2 are all 1.00.

This means the recorded exact-span evaluation found no false positives or false negatives on the evaluated benchmark splits.

Remember that the evaluation is based on this synthetic dataset and its annotation rules.

### Image redaction

The reported image residual count is zero.

The OCR audit did not identify expected PHI values remaining in the redacted images.

This is a good benchmark result, but it is not a guarantee against every possible real-world OCR or human review.

### Pseudonymization

Round-trip accuracy is 100%.

This indicates that the tested pseudonymized text could be restored exactly using the authorized mapping.

### Clinical utility

The selected clinical fields were preserved according to the project's exact normalized text-presence check.

The reported utility score is 1.00.

### Privacy risk

Development plus validation achieved a reported minimum k of 17 after mitigation.

Held-out achieved k = 3.

The target was k >= 5.

Therefore, the held-out k-anonymity target was not achieved.

This must be reported honestly.

---

# 19. Challenges encountered and the engineering lessons

The project also involved practical problems that are important to understand.

## 19.1 Incorrect annotation character positions

The annotated PHI values were present in extracted text, but some start and end positions did not match the final text.

Why does this matter?

The evaluation compares exact character positions.

If the text is correct but the offsets are wrong, the evaluation can incorrectly report a detection failure.

The dataset repair process corrected and validated the annotation offsets.

Lesson:

Character offsets are part of the data contract between extraction, detection, replacement and evaluation.

## 19.2 PDF and image coordinate mismatch

The original PDF canvas and rendered PNG image used different dimensions.

PDF coordinate dimensions:

1275 × 1650

Rendered PNG dimensions:

1658 × 2145

Why does this matter?

If we use PDF coordinates directly on the PNG, the black rectangle may appear in the wrong location.

The repair implementation accounts for the scaling difference when preparing image annotations.

Lesson:

Always understand which coordinate system a bounding box belongs to.

## 19.3 OCR email-recognition failure

EasyOCR sometimes recognized the synthetic email domain with a space instead of a dot.

For example:

patient12@example test

But the expected value was:

patient12@example.test

The email recognizer could fail because the recognized string did not match the expected pattern.

The implementation added restricted normalization and email-recovery rules.

Lesson:

OCR errors can affect downstream NLP detection. It is important to inspect the entire OCR-to-redaction pipeline rather than debugging only the final image.

## 19.4 Small held-out cohort

The held-out dataset contains only three patients.

The target is k >= 5.

This cannot be achieved within a three-record cohort.

The project reports the actual result rather than manipulating the metric.

Lesson:

A metric target must be interpreted in the context of dataset size and evaluation design.

## 19.5 Environment and dependency problems

The project used multiple Python installations.

The active interpreter did not always contain the required dependencies.

For example, Streamlit was declared in the requirements file but was not available in the environment described by the release audit.

There was also an OpenCV package metadata mismatch reported by `pip check`.

Lesson:

A Python project depends on both its source code and a compatible environment.

The same code can behave differently if the wrong interpreter or incompatible package versions are used.

---

# 20. Git and GitHub — How we published the project

After implementation, we used Git to track the project and GitHub to publish the source code.

These are related but different tools.

## 20.1 What is Git?

Git is a version-control system.

It tracks changes in files over time.

For example:

- You create a Python file.
- You modify the PHI detector.
- You fix an OCR issue.
- You update the README.

Git helps record those changes as commits.

It also allows you to inspect previous versions.

## 20.2 What is GitHub?

GitHub is an online platform for hosting Git repositories.

It allows other people to:

- View the source code
- Review documentation
- Track issues
- Contribute changes
- See the project's development history

## 20.3 What is a repository?

A repository is the project folder managed by Git.

We initialized the repository using:

`git init`

This creates the Git metadata directory and starts version tracking.

## 20.4 What is `.gitignore`?

The `.gitignore` file tells Git which files and folders should not be included as normal tracked project files.

Why did we need it?

Our project contains:

- Original synthetic dataset files
- Private pseudonymization mappings
- Encrypted artifacts
- Encryption keys
- Prediction files
- Generated private outputs
- Python cache files
- Virtual environments

We do not want these included in the public repository.

Our `.gitignore` excludes the important private directories and file patterns.

Important:

`.gitignore` does not automatically remove a file that Git is already tracking. It is best to check repository status and tracked files before publishing.

It also does not protect files that someone manually adds to a ZIP archive.

## 20.5 What is staging?

Before a commit, Git allows us to select which files should be included.

This is called staging.

We used `git add` to stage the selected source files, tests, documentation and configuration.

Then `git status` showed the staged files.

This is an important security checkpoint.

## 20.6 What is a commit?

A commit is a recorded snapshot of the staged changes.

We created the first commit with a message describing the project.

A commit gives the project a point in its development history.

## 20.7 What is a remote?

A remote is another copy of the Git repository hosted somewhere else.

In our case, the remote repository is on GitHub.

We connect it using:

`git remote add origin <repository-url>`

Here, `origin` is the conventional name for the remote.

## 20.8 What does `git push` do?

`git push` sends local commits to the remote repository.

We used:

`git push -u origin main`

This uploads the local `main` branch to GitHub and establishes the upstream relationship for future pushes.

After this, later updates can usually be published using:

`git push`

### Git workflow in simple terms

Git tracks changes locally.

GitHub hosts the repository online.

`.gitignore` excludes private and unnecessary files.

`git add` stages the selected files.

`git commit` records a snapshot.

`git remote add` connects the local repository to GitHub.

`git push` uploads the commits.

---

# 21. Important technical distinctions to remember

These are the differences you should be able to explain in an interview.

## NLP vs OCR

NLP processes language and text.

OCR converts text visible in images into machine-readable text.

Our project uses OCR first for image pages, then uses PHI detection on the recognized text.

## NER vs PHI detection

NER identifies entities in text.

PHI detection identifies entities that are sensitive in the context of patient privacy.

A disease can be a clinical NER entity without being a PHI entity.

## Hashing vs encryption

Hashing produces a one-way digest.

Encryption protects data in a reversible form using a key.

Our project uses HMAC with SHA-256 to generate consistent pseudonym identifiers and Fernet encryption to protect the mapping.

## Pseudonymization vs redaction

Pseudonymization replaces sensitive values with consistent artificial identifiers.

Image redaction covers the actual pixels containing sensitive information.

Our digital and image workflows use different methods because their inputs are different.

## Precision vs recall

Precision measures how many detections are correct.

Recall measures how many actual sensitive entities were found.

## k-anonymity vs linkage attack

k-anonymity measures the size of groups sharing quasi-identifiers.

The linkage simulation estimates how often a record belongs to a unique group under the project's simplified attacker assumptions.

## Development vs validation vs held-out

Development is used to build the system.

Validation is used to check improvements.

Held-out is reserved for final evaluation.

---

# 22. The complete project in one continuous explanation

If someone asks you to explain the project in an interview, you can describe it like this:

"Our project is a medical-record de-identification and re-identification risk analysis system.

The objective is to protect patient identity while preserving clinically useful information.

We use a synthetic medical-document benchmark containing digital-text pages and scanned image pages. We separate patients into development, validation and held-out splits so that the final evaluation is performed on previously unseen patients.

For digital text, we use Microsoft Presidio with spaCy and custom regex-based recognizers to identify PHI such as patient names, medical record numbers, email addresses, phone numbers, dates and provider information.

We also integrate a biomedical NER model using Hugging Face Transformers to identify clinical entities separately. These clinical entities are not automatically treated as PHI.

After detection, we use consistent pseudonymization. The detector's output provides the entity category and character positions. We generate deterministic pseudonyms using HMAC and SHA-256, maintain the original-to-pseudonym relationship in a mapping, and protect that mapping using Fernet encryption. We apply replacements from right to left so that character positions remain valid.

For scanned pages, we use EasyOCR to recognize text and bounding boxes. The recognized text is passed through the PHI detection logic. We then map detected character spans back to OCR word coordinates, combine bounding boxes where necessary and use Pillow to permanently cover the PHI pixels with black rectangles. PyMuPDF is used to create image-only PDFs from the redacted pages.

We audit the redacted images using OCR, including an independent RapidOCR audit, to check for residual PHI.

After the de-identification process, we evaluate privacy risk using quasi-identifiers, equivalence classes, k-anonymity and a simplified linkage-attack simulation.

We also evaluate clinical utility by checking whether selected fields such as diagnosis, medication, medical history, laboratory test and laboratory result remain present in the pseudonymized digital text.

Finally, we combine the evaluation reports into a unified JSON summary and display the results using Streamlit.

We also use automated tests to check important behaviours such as detection offsets, mapping consistency, authorized restoration, permanent pixel redaction, risk calculations and report loading.

The reported benchmark results show strong PHI detection, zero image residuals, successful pseudonymization round trips and preservation of the selected clinical fields. However, the held-out k-anonymity result is three, below the target of five, because the held-out cohort contains only three patients. We report that limitation transparently."

---

# 23. What you should understand before considering yourself confident

You do not need to memorise every line of Python.

You should be able to explain these questions in your own words:

1. Why do medical records need de-identification?
2. What is PHI?
3. What is the difference between a direct identifier and a quasi-identifier?
4. Why did we use Presidio?
5. What role does spaCy play?
6. Why did we create custom regex recognizers?
7. What is NER?
8. Why is clinical NER separate from PHI detection?
9. Why do we need character start and end positions?
10. What is the difference between precision and recall?
11. Why did we use F2?
12. What is pseudonymization?
13. Why should the same patient receive consistent pseudonyms?
14. What is HMAC?
15. What is SHA-256?
16. Why is hashing different from encryption?
17. What is Fernet?
18. Why must the encryption key be stored separately?
19. Why do we replace text from right to left?
20. What is OCR?
21. Why does OCR return bounding boxes?
22. Why do we need to connect OCR coordinates with PHI character positions?
23. What is bounding-box union?
24. Why did we use Pillow?
25. Why did we use PyMuPDF?
26. What is permanent pixel redaction?
27. What is residual PHI?
28. Why did we use an independent OCR audit?
29. What are quasi-identifiers?
30. What is k-anonymity?
31. What is an equivalence class?
32. What is a linkage attack?
33. What is generalization?
34. What is suppression?
35. How is clinical utility measured in this project?
36. Why do we need development, validation and held-out splits?
37. What is data leakage?
38. Why do we use JSON reports?
39. What does Streamlit do?
40. Why do we need automated testing?
41. What is Git?
42. What is GitHub?
43. What is `.gitignore`?
44. What is the difference between staging, committing and pushing?
45. Why is the held-out k-anonymity target unmet?

---

# 24. Final learning advice

Do not try to memorise all the library names tonight.

Understand the problem each library solves.

Think of the project as five major technical problems:

**Problem 1 — Find private information.**  
We use NLP, Presidio, spaCy, regex and clinical NER.

**Problem 2 — Protect private information in digital text.**  
We use consistent pseudonymization, HMAC, SHA-256 and Fernet.

**Problem 3 — Protect private information inside images.**  
We use OCR, bounding boxes, Pillow and PyMuPDF.

**Problem 4 — Check whether the information is still identifiable.**  
We use quasi-identifiers, k-anonymity and linkage simulation.

**Problem 5 — Check whether the medical information is still useful.**  
We use structured clinical-field preservation evaluation.

Then we connect everything using Python modules, JSON reports, automated tests and Streamlit.

The most important thing to remember:

**We are not simply removing names from medical records. We are building and evaluating a complete workflow that protects patient identity while trying to preserve useful clinical information.**

That is the central idea behind Capstone 2.
