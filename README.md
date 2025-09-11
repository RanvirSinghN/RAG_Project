# RAG_Project
Making my own RAG model where lecture notes can be used to make the database. 

A folder containing pdf lecture notes called 'Lectures' is required in the same directorty as the RAG_model notebook for it to run. This folder can contain as many pdf files of lecture notes as wanted. I have provided two as examples but more can be uploaded for the model to work. 

To test model, every cell apart from penultimate (test) must be ran and then the final cell is where the user can enter their question based on the lecture notes provided and the model will attempt to answer it. I have tested some basic questions from the provided example notes included the current user_query.

To enter your question pleaase change the 'user_query' variable. 

The model works by looping through each pdf file inside the folder 'Lectures' and then uses a function to convert these pdf pages into png images that an LLM can read for the OCR process. Once png pages are ready for each pdf, I use the gpt 4.1 mini as an OCR extractor to convert each pdf page into a string list of facts that will be used for the vector database of the RAG.

Once the overall list of facts is ready, I then used google's BERT software to embed each string in the list to make up and map the vector databse 'embedded_data_source'. 

Then the search function uses cosine similarites after embedding the user query and comparing it with the data embedddiings to see which match the prompt most. Then currently the top 5 chunks are returned ia the k value which can be altered. 

I played around with different quesies in the 'test' cell and output what top 5 chunks come up for each question. 

THe final cell then formats the prompt using gpt 4.1 mini and runs the whole model based on the user query. 

PLEASE NOTE: To run program an open api key is required 


