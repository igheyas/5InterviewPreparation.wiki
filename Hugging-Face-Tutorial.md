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

Then we create a pipline and we need to specify the task that we want to perform. In this case we want to perform 'sentiment_analysis"

You can find different available task on the website:
<img width="1708" height="902" alt="image" src="https://github.com/user-attachments/assets/f7f57899-3453-497e-bd12-82b848d0e8a3" />

You can see sentiment analysis which is just an alias of text classification

<img width="1326" height="952" alt="image" src="https://github.com/user-attachments/assets/198a2491-e900-4f97-883e-46c07c03691c" />
 You also have an question answering pipeline or a text generation:
<img width="1792" height="740" alt="image" src="https://github.com/user-attachments/assets/656c812a-e49d-461b-9913-22635b904aae" />

--a generational or a conversational pipepline. so this is how we can define a pipeline.

What a pipeline does is it gives a great and easy way to use model for inference and it abstract a lot of the things for you so you will see what I mean in a moment

<img width="1680" height="564" alt="image" src="https://github.com/user-attachments/assets/951cc1a4-40a2-46be-b469-9965f79c05c7" />

So we can now just use this classifier to classify some example text in inverted comma:

<img width="2148" height="478" alt="image" src="https://github.com/user-attachments/assets/d54c2103-e4b7-4a27-83ef-2049504bc916" />

Now prints the result and see how it looks like:

<img width="1742" height="588" alt="image" src="https://github.com/user-attachments/assets/2187f72b-7977-4566-92dd-345f76bb76cb" />
 and you see we get label as 'positive' and score 0.99:

<img width="1952" height="980" alt="image" src="https://github.com/user-attachments/assets/d149979a-6f23-4f97-991e-8910aceca149" />

So it is very confident that it is a positive sentence. 

Now let's see some more things that we can do with this pipeline:
We can add more sentence in a list and get the sentiment of all those sentences:

<img width="1862" height="670" alt="image" src="https://github.com/user-attachments/assets/4c4dfad5-182b-4b61-84da-ac129c3fe6c3" />
<img width="2166" height="764" alt="image" src="https://github.com/user-attachments/assets/174134d4-c291-4c61-955f-5e7e36f5eeed" />

All right now you can see the label and score of each sentence. 

So far we have only used a default pipeline with a default model.  Let's see how we can use concrete model and then also how we can use a concrete tokeniser.
So what we can do is we can specify the model name and I'll show you where I get this model name or string in  a moment but for now this is basically just a distillbird model which is a smaller and faster version of bird.But it was pretrained on the same corpus and then you see it was also fine-tuned and this is just the name of the dataset:

<img width="1968" height="674" alt="image" src="https://github.com/user-attachments/assets/d95c1e92-0905-494e-b93e-b21e73e1ebab" />

In this case this is the English dataset from that stanford sentiment treebank version 2. So now if we have the model name, we can give this to our model with the argument.
Now we'll switch this and see how we can use different models. First of all run this again and see this is still the same. We see this is still the same results, so it is worked and now we just use tis string to define out model. Now let's have a different approach to define our model and also a tokenizer. This will give us a little bit more flexibility later. 
To do this, we want to say from transformer we want import an auto-tokenizer and an automodel for sequence classification and this "Autokenizer" is just a generic class for tokeniser

<img width="1866" height="766" alt="image" src="https://github.com/user-attachments/assets/65b23dac-8c23-4708-9c59-d1978c92337c" />

<img width="1866" height="766" alt="image" src="https://github.com/user-attachments/assets/c15d1589-0b78-431d-b41c-242e7d579471" />

Autotokeniserformodelclassification' is also a generic class but a little bit more specific--I want to have it for sequence classification. 

<img width="1858" height="852" alt="image" src="https://github.com/user-attachments/assets/0b7c03f1-38c2-4ae7-9f80-04c987b4764c" />
'Autotokeniserformodelclassification@ is little for sequence classifier. Also if you wantt to use TensorFlow, you need to use 'tf' :tf.automodelforsequenceclassification. 
<img width="2148" height="818" alt="image" src="https://github.com/user-attachments/assets/1c2609b7-ae16-40c4-a938-6e2f6a2a26bc" />
 So if you want to use 'TensorFlow' you need to use tf.automodelforsequenceclassification. The rest are the same.
Now after importing this we can create two instances of this
<img width="1806" height="482" alt="image" src="https://github.com/user-attachments/assets/d2e264d3-a1dd-4186-ae7b-76a199d029c2" />
So this dot function is very important function in hugging face. 
So now that we have created this:
<img width="1412" height="172" alt="image" src="https://github.com/user-attachments/assets/78699d98-25bf-41be-8afc-27263752d45d" />

We can now give actual model instead of just giving string to the classifier pipeline, so we can say out model equals to our model and our tokenizer equals to our tokenizer:
<img width="1720" height="568" alt="image" src="https://github.com/user-attachments/assets/2410c0cb-9702-4409-adeb-bda382f48d50" />

Now if we run this we should still get the same results because these are the default versions and yes we still get the same result.

In the later, if you want to use a different model or tokeniser then you know how you can switch this. 

Now instead of using this pipeline, let's see how we can use this model and tokeniser directly and do some of these steps manually. This will give you a little bit more flexibility. 
<img width="1448" height="172" alt="image" src="https://github.com/user-attachments/assets/71e94e91-a5f0-45c9-a7a7-0d8276a48170" />

 So down here let's first use the tokeniser and see what this does

See last two lines:

<img width="2392" height="914" alt="image" src="https://github.com/user-attachments/assets/7b5ef98e-72b8-46ca-9db6-d37129b4e756" />
So the first of the above two lines we have called Tokeniser.tokenize() function and then string/sentence we want to tokenise. Then once we have got the tokens we can use them to get token ids out of it. 

<img width="1878" height="212" alt="image" src="https://github.com/user-attachments/assets/8b3f0229-689f-42af-9d63-4edd44cd1a07" />

This is one way how to do this or we can do this directly by saying 
<img width="1796" height="160" alt="image" src="https://github.com/user-attachments/assets/cbbf52ef-7528-4a9b-bf3b-60eb2eb3bc10" />

Now if we print these three variables to see the difference among them:
<img width="840" height="286" alt="image" src="https://github.com/user-attachments/assets/fc4559ec-b09c-429f-a5aa-5d521a589939" />
<img width="2104" height="632" alt="image" src="https://github.com/user-attachments/assets/0fbcb5bb-83e3-40c6-864b-f744fd6da931" />
Now here is the results
<img width="2568" height="452" alt="image" src="https://github.com/user-attachments/assets/d8fae3c9-9324-4ace-b86b-446f94a7b94f" />

<img width="2450" height="246" alt="image" src="https://github.com/user-attachments/assets/ccb5353a-9c65-4f01-8cac-3ff766913df8" />

In tokenizer.tokenize, we get a list of strings/words. Each word is a separate token. 

Now when we convert these tokens into ID, we get the following ID:
<img width="1718" height="68" alt="image" src="https://github.com/user-attachments/assets/66f6913c-190b-4b0e-acf0-4377591f5fec" />
Each word has a very unique ID. This is basically the mathematical/numerical representation of tokens that our model then can understand. 

If we call tokenizer directly, then we get a dictionary pack: 
<img width="2572" height="108" alt="image" src="https://github.com/user-attachments/assets/d3542dbd-191e-4142-98d2-06d6abae6a5b" />
dictionary pack: the key input ids, we also have attention mask. 
<img width="2286" height="146" alt="image" src="https://github.com/user-attachments/assets/3dfec476-9cb2-401d-a756-d9d4540f4c2b" />
Now let's focus on input IDs. When we compare input IDs with token IDs, then we can see input IDs have exact same tokens as token IDs
<img width="2250" height="76" alt="image" src="https://github.com/user-attachments/assets/006f65de-51b9-433d-b6c2-f6657e376fe4" />
Besides here we have this 101 and 102 token--this are just start and end of the string token. These input IDs are what we can pass to our model later to do the predictions manually. 
We can also use multiple sentences for our tokenisers.

Most models have training data and we pass this strings as training data and we then pass it in batch to tokeniser:
<img width="1548" height="164" alt="image" src="https://github.com/user-attachments/assets/cfd21f9f-3230-4086-a99a-79ce4114dfef" />
<img width="1678" height="398" alt="image" src="https://github.com/user-attachments/assets/9d7497c0-8679-4731-9869-f1dcbd4781f0" />
We also say truncation is equal to true:
<img width="1318" height="194" alt="image" src="https://github.com/user-attachments/assets/8e389d61-e7aa-401a-80f6-943bce689e85" />
Then we say max_length=412
<img width="1586" height="114" alt="image" src="https://github.com/user-attachments/assets/97761788-7ff5-4159-93e3-81296ae73ae9" />
pt means pytorch
<img width="2004" height="200" alt="image" src="https://github.com/user-attachments/assets/be92319d-b156-4ebd-98c0-a6722a329bdc" />
This will sure all of our samples in our batch has the same length. In this case we want a pytorch tensor returned directly. Later, I will show you what is the different if you do not use tensor_returns. Let's first print this batch and see how it looks like:
<img width="1922" height="296" alt="image" src="https://github.com/user-attachments/assets/8e3eca53-1808-4f65-8641-d7f37c61da96" />

Then we see we get a dictionary and again and then we see keys attention IDs, attention mask.  
<img width="2574" height="452" alt="image" src="https://github.com/user-attachments/assets/0c9ece2b-b2f0-4100-9ec3-039f5ed5c90c" />
So the first one is for first sentence and the second one is for the second sentence.
input IDs--uniques IDs and attention masks are two sensors. 
Now we can pass it to our model:
<img width="710" height="192" alt="image" src="https://github.com/user-attachments/assets/6812a7fd-b734-458e-82ca-213659aa456f" />
no_grad is for our gradient tracking. 

<img width="778" height="180" alt="image" src="https://github.com/user-attachments/assets/9a2e8fd6-3097-4f07-a689-89c13eff3ec5" />
with two asterisk--we unpack. In tansorflow we don't do this.
<img width="828" height="212" alt="image" src="https://github.com/user-attachments/assets/66344e5c-f92f-480e-be67-af4eb76de568" />

These are just the raw values.
For actual predcition probabilities we can use softmax:
<img width="1040" height="168" alt="image" src="https://github.com/user-attachments/assets/d83a1d8b-4642-43dd-873b-bc0c2af74f06" />

dim=dimension which is 1. Now print this. 

<img width="1134" height="406" alt="image" src="https://github.com/user-attachments/assets/99b045b7-8ac8-40f5-98b5-3bccc55bb9ec" />

Now let's do one more thing. Let's convert the label
<img width="1648" height="606" alt="image" src="https://github.com/user-attachments/assets/51ef349a-af37-4cf8-aefd-e072d790094c" />
<img width="2518" height="772" alt="image" src="https://github.com/user-attachments/assets/701a03f8-6b04-4d11-a4fa-8325050c8556" />

Onve we have fine-tuned our tokenizer and model. we can save them and call them as required:

<img width="1544" height="802" alt="image" src="https://github.com/user-attachments/assets/5e545f8f-0526-4d04-9ba9-f46e79fd467e" />

<img width="1416" height="904" alt="image" src="https://github.com/user-attachments/assets/89684552-f241-4ed3-9662-f85d99bd1645" />

<img width="1396" height="898" alt="image" src="https://github.com/user-attachments/assets/032d2777-d335-450c-8c41-ba10926e10f4" />

Now let's see how we can use a different model.
To fined  a model you can go to Hugging Faces's model hub:
<img width="1580" height="874" alt="image" src="https://github.com/user-attachments/assets/bad9ad47-f6d4-412d-9aac-4b6ec985cdcc" />

time: 29:14