Source: https://www.youtube.com/watch?v=GSt00_-0ncQ

In this tutorial we will talk about how to start with hugging face and the transformer library. The hugging face transformer library is perhaps the most popular NLP library right now. It can be contacted directly with the pytorch or tensorflow. It provides state of the art natural language processing model and a very clean API that makes it simple to build powerful NLP pipelines. so today we have first look at the library and perform sentiment classification algorithm. I'll show some basic functions. Then we will look at the model hubs and then I'll show you how you can fine-tune your own model. So let's get started. 
To get started you should either install pytorch or tensorflow first. And then in order to install the transformer library, you just have to say: 
pip install transformers

<img width="744" height="262" alt="image" src="https://github.com/user-attachments/assets/f81fa02e-49f1-4eca-92a7-67c489317448" />

Or there's also a conda installation command that you can find on the installation page. 
 

Now let's start using transformers
<img width="906" height="354" alt="image" src="https://github.com/user-attachments/assets/e2b6ee40-737a-4dd3-9789-1a706a5d95c0" />


import some utilities that we need from pytorch libraries:

<img width="814" height="234" alt="image" src="https://github.com/user-attachments/assets/4ac7b350-0652-4d99-bbd9-8c1b3f220a6c" />