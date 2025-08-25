Introduction to Bag of Words
We are continuing our discussion on Natural Language Processing (NLP). Previously, we covered one-hot encoding as a method to convert text into vectors. Now, we will explore the second technique: Bag of Words. This method is crucial for simple tasks such as sentiment classification or general text classification problems. For example, it can be used to determine whether an email is spam or not.

Dataset Example
Consider a dataset containing positive and negative statements. For illustration, we have three sentences:

"He is a good boy."
"She is a good girl."
"Boy and girl are good."
All these sentences are positive, so their output labels are ones. In supervised machine learning, knowing the output labels is essential.

Preprocessing Steps
The first step in Bag of Words is preprocessing the text data. This involves several sub-steps:

Lowercasing: Convert all words to lowercase to avoid treating the same word differently due to capitalization. For example, "Boy" and "boy" should be considered the same.
Stop Words Removal: Remove common words such as "he", "she", "is", "a" which do not contribute significantly to the meaning for tasks like sentiment analysis.
After lowercasing and removing stop words, the sentences become:

Sentence 1: "good boy"
Sentence 2: "good girl"
Sentence 3: "boy girl good"
Vocabulary Creation
Next, we create a vocabulary from the dataset. The vocabulary consists of unique words across all sentences. For our example, the vocabulary is:

good
boy
girl
We also count the frequency of each word across the sentences:

"good": 3 times
"boy": 2 times
"girl": 2 times
These frequencies can be ordered in descending order to prioritize more frequent words.

Vocabulary Size and Feature Selection
The vocabulary size in our example is 3. In larger datasets, the vocabulary can be very large. It is not always necessary to use all words as features. Words that appear very infrequently, such as only once, can be excluded to reduce dimensionality. When coding Bag of Words, we can select the top N features based on frequency to improve efficiency.

Vector Representation of Sentences
Using the vocabulary as features, each sentence is converted into a vector indicating the presence or frequency of each word:

| Word | good | boy | girl | |-------|-------|-----|------| | Sent1 | 1 | 1 | 0 | | Sent2 | 1 | 0 | 1 | | Sent3 | 1 | 1 | 1 |

Here, "1" indicates the presence of the word in the sentence, and "0" indicates absence. This vector representation enables us to input text data into machine learning models.

Binary vs Normal Bag of Words
There are two variants of Bag of Words:

Binary Bag of Words: The vector elements are either 0 or 1, indicating absence or presence of a word regardless of frequency.
Normal Bag of Words: The vector elements represent the frequency count of each word in the sentence.
For example, if the word "good" appears twice in a sentence, the normal Bag of Words vector will have a count of 2 for "good", whereas the binary Bag of Words vector will have 1.

Summary
In summary, Bag of Words converts text into numerical vectors by:

Lowercasing and removing stop words.
Creating a vocabulary of unique words.
Representing sentences as vectors based on word presence or frequency.
These vectors can then be used as input features for machine learning algorithms to perform tasks such as sentiment analysis or spam detection.

Next Steps
In the next lecture, we will discuss the advantages and disadvantages of Bag of Words, similar to how we analyzed one-hot encoding. You are encouraged to try these steps on your own datasets to gain practical understanding.

Key Takeaways
Bag of Words is a fundamental technique to convert text into vectors for tasks like sentiment classification.
Preprocessing steps include lowering all words and removing stop words to focus on important terms.
Vocabulary is created by identifying unique words and their frequencies across sentences.
Bag of Words vectors represent sentences as counts or binary presence of vocabulary words, enabling machine learning applications.
