Documentation 

**1\. What is your project idea about?**  
We are both Informatics majors concentrating on Human-Centered Data Science and how to create technical systems with users' perspectives in mind. A large part of our curriculum involves reading research papers or case studies on past examples where users' information or perspectives have been violated or pushed aside. We are required to read *a lot* of academic articles and research papers, and use UT libraries or ACM to find these scholarly works. We thought it would be helpful to create a search function with a collection of curated research. This would include a text file with names, titles, and article topics, along with a program where a user would give a keyword, and top articles would be returned based on their search. Instead of just looking for the article that matches the user request the best, we would rank all the papers, shown in order, from most to least relevant. 

**2\. If you use any datasets, describe the dataset and provide how one can access and download it.**  
We have 40 research paper PDFs that we downloaded and then uploaded into our GitHub repository. They are all accessible to download there, and you would have to upload them into your Google Colab environment to properly run our program. 

**3\. Describe your design for main packages, classes, methods, functions, and iterations between them.**  
In order to extract information from the uploaded PDFs, we used the module PyMuPDF and the library fitz, which allowed us to parse and analyze the documents. Additionally, lists and dictionaries were used to store keywords and file names for access across the program. We iterated through the documents while checking for keywords, which allowed us to get their frequencies. We then created a heapsort and heapify function in order to rank papers and keywords with the highest frequencies. Our main output to the user included rankings of papers by topic and ranked papers based on keywords. The user could choose whichever topic and top keywords they’d like.

**4\. Describe any libraries that you use.**  
We used the PyMuPDF module, which allowed us to extract text, parse text, and manipulate the PDF files. The module includes the fitz library, which we used to open and get information from the PDFs. 

**5\. Describe the data structures you use.**  
We used lists to declare keywords and the most common keywords at the beginning of our program. As we iterated through our code, we kept a word list and dictionary called ‘active\_counts’ that kept track of words and their frequencies. We used a heapsort algorithm in order to organize the papers and rank them based on the frequencies counted. It organizes the list of papers as a tree and compares the scores and swaps papers until it’s been appropriately organized. Then we reverse the results so that the highest-relevancy-score papers are in the beginning and display the results.

**6\. Design some Test cases that can test the correctness of your software.**  
Since we had many files to search through, we had to make sure the correct files were going towards the correct chosen topic. We tested to make sure the correct PDFs were being searched. Also, we counted the frequency of keywords and then ranked them based on the number of times they appeared. We had a couple of trial-and-error runs to ensure the papers were being ranked correctly, from highest to lowest, and by the correct dictionary value. 

**7\. What are your current expectations of your software? For example, do you expect that it works well? What are the expected weaknesses?**   
 The current software is feasible and works well with the data and the structure we developed. When we complete the classification and ranking so that it matches the user's request, the output of our program should be straightforward.  There is still room for improvement to have multiple people, not just in our field, but in any field, be able to utilize the program. Having a larger set of research papers would allow us to output more reliable results, as we are working with just a pool of 40\. We could also include input keywords so users themselves could determine what they want to find rather than predetermined ones.

