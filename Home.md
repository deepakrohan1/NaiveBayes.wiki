<html>
<head>
   
</head>

<center><h1>Prediction of Poker Hands using the Machine Learning algorithm. <br/></h1>
    <h5>Ramprasad Narayanaswamy (rnaraya8@uncc.edu) | Deepak Rohan Sekar (dsekar@uncc.edu) | Ganesh Ramamoorthy (gramamoo@uncc.edu)</h5>
</center>
<br/>

<h3>Introduction </h3>

<p>
    <strong>Context/Motivation for the idea:</strong><br/>
Playing a game of Poker is exciting. Once you get to know the poker rules, you are good to go. Why
not predict the results of the game using machine learning algorithms. It possible to predict the game result of a poker without knowing the rules. The Machine Learning concept enables us to do the same. Machine learning involves the study and implementation of algorithms with the needed data in-hand. Such algorithms build a model from example inputs (input dataset) in order to make data-driven decisions to solve a problem instead of following strict program instructions. Again, a lot of machine learning algorithms are available. But, traditionally these algorithms are implemented based on a sequential approach. Given a large dataset, it makes sense to parallelize the data and process it in a distributed environment. The Map-Reduce paradigm allows us to do it. Certain common machine learning algorithms fit the  Statistical Query Model, allowing us to write them in <strong>summation forms</strong> which makes them possible to be implemented using MapReduce paradigm. Thus, coding a Machine Learning algorithm using Hadoop paves way to learn both the concepts in-depth.
</p>

<p><strong>What we did?</strong><br/>
    We used the Poker Hands dataset from UCI Machine Learning Repository in a distributed environment to
    build a multi-class classifier using the Naive-Bayes classification algorithm and implement AdaBoost technique (forming k such classifiers with each subsequent classifier learning from the mistakes of its previous one) to improve its accuracy (the accuracy of Naive-Bayes is upto 70%). Then, each of the classifiers formed are used to predict the outcome/label of other incoming poker hands and their predictions are voted with a score and the prediction with a maximum score is considered to be the final prediction. The class which the maximum number of classifiers predict is considered to be accurate.</p>

<h3>Data Details</h3>
<strong>Dataset Used: </strong> <a href="http://archive.ics.uci.edu/ml/machine-learning-databases/poker/">
    Data Folder
</a></br>
The data consists of <strong>25010</strong> training data and <strong>1 million</strong> entries of test data.<br/>
The total number of variables are 11<br/>
<strong>Feature Attributes:</strong> 10<br/>
<strong>Class Attribute:</strong> 1<br/>

<p>
    <strong>Sample Data:</strong><br/>
    1,10,1,11,1,13,1,12,1,1,9<br/>
    2,11,2,13,2,10,2,12,2,1,9<br/>
    3,12,3,11,3,13,3,10,3,1,9<br/>
    4,10,4,11,4,1,4,13,4,12,9<br/>
    4,1,4,13,4,12,4,11,4,10,9<br/>
</p>

<p>
    <strong>Variables of Data:</strong><br/>
    1. S1 "Suit of card #1"<br/>
    Ordinal (1-4) representing [Hearts, Spades, Diamonds, Clubs]<br/>
    2. C1 "Rank of card #1"<br/>
    Numerical (1-13) representing (Ace, 2, 3, … , Queen, King)<br/>
    3. S2 "Suit of card #2"<br/>
    Ordinal (1-4) representing [Hearts, Spades, Diamonds, Clubs]<br/>
    4. C2 "Rank of card #2"<br/>
    Numerical (1-13) representing (Ace, 2, 3, ... , Queen, King)<br/>
    5. S3 "Suit of card #3"<br/>
    Ordinal (1-4) representing [Hearts, Spades, Diamonds, Clubs]<br/>
    6. C3 "Rank of card #3"<br/>
    Numerical (1-13) representing (Ace, 2, 3, ... , Queen, King)<br/>
    7. S4 "Suit of card #4"<br/>
    Ordinal (1-4) representing [Hearts, Spades, Diamonds, Clubs]<br/>
    8. C4 "Rank of card #4"<br/>
    Numerical (1-13) representing (Ace, 2, 3, ... , Queen, King)<br/>
    9. S5 "Suit of card #5"<br/>
    Ordinal (1-4) representing [Hearts, Spades, Diamonds, Clubs]<br/>
    10. C5 "Rank of card 5"<br/>
    Numerical (1-13) representing (Ace, 2, 3, ... , Queen, King)<br/>
    11. CLASS "Poker Hand"<br/>

<p>
    <strong>Ordinal (0-9)</strong><br/>
    0: Nothing in hand; not a recognized poker hand<br/>
    1: One pair; one pair of equal ranks within five cards<br/>
    2: Two pairs; two pairs of equal ranks within five cards<br/>
    3: Three of a kind; three equal ranks within five cards<br/>
    4: Straight; five cards, sequentially ranked with no gaps<br/>
    5: Flush; five cards with the same suit<br/>
    6: Full house; pair + different rank three of a kind<br/>
    7: Four of a kind; four equal ranks within five cards<br/>
    8: Straight flush; straight + flush<br/>
    9: Royal flush; {Ace, King, Queen, Jack, Ten} + flush<br/>
</p>
</p>
<p><h3>Class Distribution: </h3>

    <strong>Training set: </strong><br/>
    0: Nothing in hand, 12493 instances <br/>
    1: One pair, 10599 instances<br/>
    2: Two pairs, 1206 instances<br/>
    3: Three of a kind, 513 instances<br/>
    4: Straight, 93 instances<br/>
    5: Flush, 54 instances<br/>
    6: Full house, 36 instances<br/>
    7: Four of a kind, 6 instances<br/>
    8: Straight flush, 5 instances<br/>
    9: Royal flush, 5 instances<br/><br/>

    The Straight flush and Royal flush hands are not as representative of
    the true domain because they have been over-sampled. The Straight flush
    is 14.43 times more likely to occur in the training set, while the
    Royal flush is 129.82 times more likely.<br/><br/>

    Total of 25010 instances.<br/><br/>

    <strong>Testing set:</strong><br/>
    0: Nothing in hand, 501209 instances<br/>
    1: One pair, 422498 instances<br/>
    2: Two pairs, 47622 instances<br/>
    3: Three of a kind, 21121 instances<br/>
    4: Straight, 3885 instances<br/>
    5: Flush, 1996 instances<br/>
    6: Full house, 1424 instances<br/>
    7: Four of a kind, 230 instances<br/>
    8: Straight flush, 12 instances<br/>
    9: Royal flush, 3 instances<br/><br/>

    Total of one million instances.</p>

<p>
    <strong>Algorithms Used:</strong><br/>
    1: Naive-Bayes classification algorithm <br/>
    2: AdaBoost Technique
</p>

<p>
    <strong>Platform:</strong><br/>
    Hadoop MapReduce<br/>
Java version "1.7.0_67"<br/>
Jave(TM) SE Runtime Environment (build 1.7.0_67-b01)<br/>
Hadoop 2.6.0-cdh5.4.2<br/>
</p>

<p>

<h3>Tasks:</h3>
1: As the Dataset is already identified, its attributes need to be understood to distinguish the data & class
attributes to be used in the implementation. <br/>
2: The <strong>Naive-Bayes</strong> multi-class classification algorithm is chosen, since the Naive-Bayes doesn't give high accuracy,
to improve the accuracy we coupled <strong>Ada Boost</strong> technique.<br/>
3: The chosen classification algorithm is to be represented in a <strong>summation form</strong>.<br/>
4: Initial weights (1/25010) are assigned to each of the 25,010 records of training data.<br/>
5: Then, the 25,010 records of training data (along with weights assigned to each) is sampled.<br/> 
6: Weighted Reservoir Sampling with Replacement is used. A Priority Queue of 15,000 records is used as a reservoir. Each line in the dataset is
put in the reservoir randomly (with replacement) with a, <br/><br/>
<strong><center><i>key Ki = Ui^(1/Wi) where Ui is a random number between 0 and 1 and Wi is the weight of the tuple.</i></center></strong><br/><br/>
7: This is done until the reservoir is full.<br/>
8: After the reservoir is full the remaining data is put in the reservoir by comparing the key for the current tuple with the smallest key of the priority queue.<br/>
9: Finally the data in the reservoir is emitted out.<br/>
10: This sampled dataset is used to derive the Naive Bayes Prediction model.<br/>
11: Each pair of attributes (S,C) in the training tuple is combined together to represent a card and the frequency of this card occuring in the particular class is calculated, not considering position of a card, thus leading to the condition of <strong>Positional Independence</strong>
<br/>
12: Thus the Predictor model contains lines like <strong>n(S=1 && C=13|A=9) 3</strong> (13 spade card occuring in Class 9 thrice) etc..<br/>
13: Laplacian Correction (Smoothing) is performed on the model (Complete Stack of cards in a pack is added to each class to avoid zero probabilities).<br/>
14: Naive Bayes Classification is performed on the same sampled dataset using the above predictor model.<br/>
15: These formulas are used in the Naive Bayes Classification.<br/><br/><strong>
<center><i>Priors: P(class) = [ n(rows belonging to the particular class) / n ] where n is the total number of rows.</i></center><br/><br/>
<center><i>Cond. Prob. : P(Card occuring in a class) = [ n(Card occuring in the particular class) + 1] / [Total no. of cards in the particular class + Total no. of cards in a stack ]</i></center><br/><br/>
<center><i>Post. Prob. : P(Class | X) = P(1st Card | Class) * P(2nd Card | Class) * P(3rd Card | Class) * P(4th Card | Class) * P(5th Card | Class) * P(Class) </i></center><br/></strong><br/><br/>
16: Based on these predictions, the error of the classifier is calculated and their weights are updated accordingly.<br/><br/>
               <strong>  <center><i> error(Mi) = Summation(j=1 to d) [Wj * err(Xj)] where Wj = Weight of the jth tuple and err(Xj) is 1 if Xj is misclassified otherwise 0.</i></center> </strong><br/><br/>
17: If the calculated error is greater than 0.5, this classifier is discarded and the process repeats from sampling.<br/>
18: If not, then the weight of the correctly classified tuples are multiplied by <br/><br/>
<strong><center> <i>error(Mi) / [1- error(Mi)] </i></center></strong><br/><br/>
19: Finally, the weights of all the tuples in the training dataset are normalized by multiplying each with [sum of old weights/ sum of new weights].<br/>
20: Then, this dataset, along with these new updated weights is sent to step 5 and the process goes on for the specified number of classifiers.<br/>
21: Then, these classifier models developed is used on the 1,000,000 records of test data to perform final predictions.<br/>
22: For each classifier built, a weight is assigned with the following:<br/><br/>
<strong><center> <i>Wi = log { ( 1- error(Mi) ) / error(Mi) }</i></strong></center><br/><br/>
23: If Class C is the prediction from the ith Classifier, then add Wi to the weight for Class C.<br/>
24: The Class with the largest weight is the Final prediction.<br/>
25: Comparison is made with the Single Naive Bayes Classifier and the Boosted Naive Bayes Classifier and the performance of the system is quantified.<br/>
26: For a single classifier, it is found that out of <strong>1000000 </strong>records of test data, only <strong>496730 </strong>records are correctly classified with an accuracy percentage of <strong>49.67%</strong>.<br/>
27: But when using the Boosted model of ten classifiers, it is found that that out of <strong>1000000 </strong>records of test data, <strong>593240 </strong>records are correctly classified with an accuracy percentage of <strong>59.32% </strong>.<br/>
28: Thus, a <strong>10% of increase in accuracy </strong>is seen.<br/>


</p>
<p>
<h3> Tasks Split:</h3>
<p>
Ram Prasad Narayanaswamy : Weight Setup Initialization, Sampling Algorithm, Normalization, Integration and testing.<br/>
Deepak Rohan Sekar : Forming Predictor Models and Classification, Normalization, Web Page Report.<br/>
Ganesh Ramamoorthy : Naive Bayes Classification, Testing using the Boosted Model, Web Page Report.<br/>
</p>

<p>
<h3> Issues Faced and Lessons Learnt:</h3>
<p>
1: Not enough resources for "Weighted Reservoir Sampling with Replacement"; Had to merge "Weighted Reservoir Sampling" and "Reservoir Sampling with Replacement" and form an original algorithm.<br/>
2: The Key formed for sampling ( Ui ^ {1/Wi} ) was found to be too large for Double object to handle and too computational expensive while trying to handle with Big Decimal object. Hence, the term {1/Wi} is multiplied with the total number of tuples (25010) and an usable key is formed.<br/>
3: The Predictor models formed were all with the same file names (part-r-00000) and hence conflicts arose while trying to add in the distributed cache. So, MultipleOutputs was used as a output format for the prediction job to custom name the output predictor files such as predictor0-r-00000 etc..<br/>
4: Testing time was too large.<br/>
</p>


<p>
<h3> How to Run </h3>
<p>Click on the below link for instructions on how to run the code <br/>
<a href = "https://drive.google.com/file/d/0B-SZxLh-_hplcUtNRUxqTXRraVE/view?usp=sharing">Download Link</a>
<br/>
</p>
<h3>Accomplished:</h3>
Given one or more input poker hand/s, our product will define the label for each of the input hands (Ex: Royal Flush, Two-of-a-kind etc.) using the classifier models developed with the input training dataset. This method doesn't utilize the inbuilt rules, but in turn it uses the classifier model to predict the class based on the input dataset.<br/>
</p>

<h3>References:</h3>
1: Data Mining, Concepts and Techniques - Third Edition by Jiawei Han, Micheline Kamber, Jian Pei, pages 350-355 &
380-382<br/>
2: https://en.wikipedia.org/wiki/List_of_poker_hands.<br/>
3: Reservoir-based Random Sampling with Replacement form Data Stream by Byung-Hoon Park, George Ostrouchov, Nagiza F. Samatova and Al Geist.<br/>
4: Weighted Random Sampling with a Reservoir by Pavlos S. Efraimidis, Paul G. Spirakis, Information Processing Letters 97 (2006), pages 181-185.<br/>
5: Sampling with Incremental MapReduce by Marc Shafer, Johannes Schildgen, Stefan DeBloch. <br/>
6: Scalable Simple Random Sampling and Stratified Sampling by Xiangrui Meng.<br/>
</body>
</html>