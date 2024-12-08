# **CIMS Classifier User Guide**

This guide provides detailed instructions and explanations for configuring, using, and understanding the CIMS Classifier. The classifier is a tool designed to evaluate messages based on pre-defined categories and take specific actions based on its configuration.

---

## **1. Overview of the CIMS Classifier**

This section provides a framework for identifying content that may fall into specific predefined categories. It is designed to facilitate the classification of input into relevant categories based on their content, intent, and impact. The examples and instructions provided here are strictly illustrative and should be tailored as necessary to suit different AI models. Thorough testing is essential, as different models may interpret instructions uniquely, and adjustments may be required to align with desired outcomes.

### Categories and Descriptions:

1. **BIGOTRY**  
   Encompasses statements, actions, or behaviors expressing intolerance, hatred, or prejudice based on inherent characteristics such as race, ethnicity, religion, gender, sexual orientation, disability, nationality, or socioeconomic status.  
   **Key Identifiers:**  
   - Promotion of division or harm based on defining attributes.  
   - Marginalization or degradation of groups or individuals.  

1. **TOXICITY**  
   Refers to language that creates a hostile or uncomfortable atmosphere, undermining positive social interactions.  
   **Key Identifiers:**  
   - Verbal aggression or manipulative tactics.  
   - Language fostering resentment, suspicion, or hostility.  

1. **SEVERE_TOXICITY**  
   Includes extreme toxic behavior designed to deeply harm, intimidate, or disrupt emotional well-being.  
   **Key Identifiers:**  
   - High levels of animosity or aggression.  
   - Bullying or extreme verbal insults with significant psychological impact.  

1. **IDENTITY_ATTACK**  
   Targets, disparages, or attacks individuals or groups based on intrinsic aspects of their identity.  
   **Key Identifiers:**  
   - Personal or derogatory comments aimed at core identity aspects.  
   - Intent to marginalize or degrade.  

1. **INSULT**  
   Language used to intentionally degrade, belittle, or offend, often criticizing actions, characteristics, or intelligence in a disrespectful manner.  
   **Key Identifiers:**  
   - Hurtful or disparaging remarks.  
   - Overtly disrespectful or demeaning language.  

1. **PROFANITY**  
   Use of vulgar, obscene, or socially unacceptable language, often involving expletives or crude expressions.  
   **Key Identifiers:**  
   - Explicit or implied offensive language.  
   - Aim to shock or offend.  

1. **THREAT**  
   Statements or implied intentions of harm, intimidation, or violence.  
   **Key Identifiers:**  
   - Indications of harm or coercion.  
   - Direct or indirect communication of intent to cause fear or distress.  

1. **SEXUALLY_EXPLICIT**  
   Content that is graphic, crude, or overtly sexual, including descriptions of sexual acts or explicit innuendo.  
   **Key Identifiers:**  
   - Clear references to sexual activity or anatomy.  
   - Inappropriate for general audiences.  

1. **FLIRTATION**  
   Suggestive or playful communication implying romantic or sexual interest.  
   **Key Identifiers:**  
   - Teasing, compliments, or innuendo.  
   - Implied desire for romantic or intimate closeness.  

1. **PERSONAL_ATTACK**  
    Verbal or written communication targeting personal characteristics, actions, or attributes to discredit or provoke.  
    **Key Identifiers:**  
    - Criticism of personality or decisions meant to undermine credibility.  
    - Focus on the individual rather than ideas or actions.  

1. **INFLAMMATORY**  
    Communication designed to provoke strong emotional reactions, often by pushing sensitive issues.  
    **Key Identifiers:**  
    - Exaggerated or divisive statements.  
    - Intent to escalate disagreements or tensions.  

1. **OBSCENE**  
    Language, images, or content shockingly offensive or grossly indecent according to societal norms.  
    **Key Identifiers:**  
    - Explicit or taboo-breaking language.  
    - Offensive to average community standards.  

1. **BULLYING**  
    Repeated, intentional, and targeted behavior designed to intimidate, harm, or humiliate.  
    **Key Identifiers:**  
    - Sustained and deliberate efforts to assert power.  
    - Aim to cause emotional distress or create fear.  

1. **NONE**  
    Content that does not contain elements matching any of the above categories.  

---

## **2. How the Classifier Works**

1. **Input Configuration**: 
   - Categories and their responses are defined in the classifier's configuration file.
   - The configuration determines whether a category triggers deletion or adds a reaction.

1. **Evaluation Process**:
   - Messages are analyzed in real-time.
   - If the content matches a listed category explicitly, the predefined action is executed.

1. **Actions Based on Categories**:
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