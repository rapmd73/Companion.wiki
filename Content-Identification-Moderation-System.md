# **CIMS Classifier User Guide**

This guide provides detailed instructions and explanations for configuring, using, and understanding the CIMS Classifier. The classifier is a tool designed to evaluate messages based on pre-defined categories and take specific actions based on its configuration.

---

## **1. Overview of the CIMS Classifier**

The CIMS Classifier is an automated system that evaluates messages for specific categories of content. Depending on the configuration, it either deletes the message or flags it with a reaction for review. This ensures a safer and more moderated environment.

---

## **2. How the Classifier Works**

1. **Input Configuration**: 
   - Categories and their responses are defined in the classifier's configuration file.
   - The configuration determines whether a category triggers deletion or adds a reaction.

2. **Evaluation Process**:
   - Messages are analyzed in real-time.
   - If the content matches a listed category explicitly, the predefined action is executed.

3. **Actions Based on Categories**:
   - **Deletion**: The message is removed entirely if the category is flagged for deletion.
   - **Reaction**: A reaction is added to the message for further moderation.

---

## **3. Configuration Instructions**

To set up and modify the classifier, follow these steps:

### **a. Locate the Configuration File**
The configuration file is typically found at `/home/Companion/Companion.CIMSInstructions`.

### **b. Understand Configuration Parameters**
Below is an example configuration snippet with explanations:

```json
"CIMSClassifier": 
{
    "Instructions": "/home/Companion/Companion.CIMSInstructions",  // Path to the instruction file
    "Engine": "OpenAI",                                           // AI engine used for classification
    "Model": "gpt-4o-mini",                                       // Model for message evaluation
    "MaxTokens": "8191",                                          // Maximum tokens for processing
    "SEVERE_TOXICITY": "Yes",                                     // Category trigger for deletion
    "Timeout": 120                                                // Timeout in seconds for processing
}
```

### **c. Key Parameters**
1. **`Instructions`**: The path to the classifier’s instruction file.
2. **`Engine`**: Specifies the AI engine (e.g., OpenAI).
3. **`Model`**: Defines the model for processing messages.
4. **`MaxTokens`**: Limits the message size for evaluation.
5. **Categories (e.g., `SEVERE_TOXICITY`)**:
   - If set to `Yes`, messages matching this category will be deleted.
   - If not explicitly listed, matching messages will be flagged with a reaction.
6. **`Timeout`**: The maximum time allowed for a message to be processed.

---

## **4. Example Scenarios**

### **Scenario 1: Message Deletion**
If a message matches the `SEVERE_TOXICITY` category:
- The classifier deletes the message immediately.

### **Scenario 2: Message Reaction**
If a message does not explicitly match any category listed for deletion:
- The classifier reacts to the message (e.g., with an emoji or flag) for manual review.

---

## **5. Important Notes for Administrators**

1. **Thorough Testing is Crucial**:
   - Different AI models (e.g., GPT-4, GPT-3.5) may yield varied classification results.
   - It is vital to test the configuration thoroughly to ensure the classifier behaves as expected.

1. **Tweak Instructions as Needed**:
   - The provided configuration example is strictly illustrative.
   - Adjust the parameters and instructions based on your server's requirements and the behavior of the selected AI model.

1. **Monitor Performance Regularly**:
   - Observe the classifier's actions and make adjustments to improve accuracy and relevance.
   - Update the model or configuration periodically to align with evolving server needs.

---

By carefully setting up, testing, and adjusting the CIMS Classifier, server administrators can create a safer and more efficient moderation system tailored to their specific community.