# Timelog

* Countermeasure Privacy Attacks to strengthen Federated Learning
* Marina San Jose Pena
* 2569221S
* Nguyen Truong

* 20/09/23 [1 hour] Researching basics of Federated Learning and its applications.
* 26/09/23 [0.5 hours] Meeting with Nguyen. Learnt overview of the project and future steps.
* 28/09/23 [3 hours] Reading papers and articles about Federated Learning, Machine Learning, the threats and attacks on FL.
* 29/09/23 [4 hours] More researching and making presentation from learnings.
* 02/10/23 [0.5 hours] Meeting with Nguyen. I should focus on learning about FL and the client, not the threats for now.
* 06/10/23 [2.5 hours] Understanding CNN image classification and reading about Google's Federated Learning uses
* 08/10/23 [5 hours] Reading papers about Regression and the role of the client in FL. Making presentation for meeting.
* 09/10/23 [3 hours] Installing TensorFlow: did not manage to install TensorFlow or TensorFlow-FL. Need to install conda and cuda first.
* 10/10/23 [2.5 hours] Installed TensorFlow on WSL. Had meeting with Nguyen and agreed I should do the development on Google Collab
* 14/10/23 [2 hours] Making demo on Goolgle Collab
* 15/10/23 [3 hours] Making demo on Goolgle Collab
* 17/10/23 [5 hours] Finishing demo before meeting: I answered all the necessary questions. Making a model for a different dataset.
* 19/10/23 [5 hours] Adjusting model. Accuracy is only ~70% so make new model using keras: accuracy is 90%. Took a long time to figure out how to plot it.
* 21/10/23 [2 hours] Integrate cifar10 model with federated learning demo: was not able to do it as the datastructures are different
* 22/10/23 [9 hours] Looking at online code and documentation to make non iid data split: was not able to split the data
* 23/10/23 [6 hours] Still trying to implement non iid. Managed to implement random selection of clients. Implemented random split instead.
* 24/10/23 [4 hours] Try to fix issue of using too much RAM: need to find a different way to create the dataset.
* 25/10/23 [2 hours] Move from TensorFlow to Pytorch. Build Federated Learning environment.
* 27/10/23 [4 hours] Continue building a system using Pytorch.
* 31/10/23 [4.5 hour] Adapt code to use CIFAR10. Started different approach on another file: the loss is very high and rising every epoch.
* 02/10/23 [3 hours] Implement non-iid dirichlet distribution of data.
* 04/11/23 [3 hours] Fix bugs. Move code to Google Colab: accuracy of model is around 70% when 10% of users is chosen every round.
* 8/11/23 [1 hour] Trying to improve accuracy: maximum accuracy 68%.
* 09/11/23 [2 hours] Looking at different datasets to use: found the NIH Chest XRay which could be suitable.
* 10/11/23 [1 hour] Trying to improve accuracy. Changed from resnet34 to resnet18: maximum accuracy ~75%.
* 11/11/23 [1 hour] Running model and changing parameters (learning rate, epoch number, model) to increase accuracy: maximum accuracy achieved ~86%
* 13/11/23 [4 hours] Researching about different attacks on Federated Learning: found specially two that I am interested about: backdoor attacks (semantic) and free riding attacks. Making slides for meeting.
* 19/11/23 [3 hours] Reading papers about semantic backdoors and how they are carried out
* 20/11/23 [4 hours] Reading more papers and researching about topics covered in those papers. Making slide presentation for meeting. 
* 21/11/23 [1 hour] Attempting to use Google Colab with the dataset downloaded on my computer or on the cloud: dataset is too large, will need to develop on my own machine.
* 23/11/23 [3.5 hours] Starting backdoor attack. Created subset of data to modify: might have to be modified before running code
* 24/11/23 [1 hour] Adapting code to use Chest XRay dataset
* 25/11/23 [2 hours] Read NIH Chest XRay dataset to be used with rest of the code
* 09/12/23 [3 hours] Attempt to add trigger before training: the trigger dissapears at training
* 10/12/23 [1.5 hours] Debug connecting to stlinux: could not find out why I cannot connect
* 11/12/23 [3 hours] Make adversary's dataset: images are sepparated and a trigger is added to them
* 13/12/23 [4 hours] Make several changes to hyperparameters: cannot improve model accuracy
* 14/12/23 [3 hours] Add mark to images before attack.
* 15/12/23 [2 hours] Make sure distribution of labels is even: now the model can improve accuracy on labels with few data points
* 09/01/24 [5 hours] Implement backdoor attack on Cifar 10: Accuracy of backdoor is very low but main task accuracy is no different.
* 10/01/24 [7 hours] Try different model structures (resnet18, resnet34, vgg13, densenet121): resnet34 performed best
* 11/01/24 [3 hours] Fix code to not ignore images with 2 labels.
* 12/01/24 [1.5 hour] Implement FashionMNIST: accuracy reached 80%
* 13/01/24 [3 hours] Change how the adversary trains: accuracy of main task is no longer affected but backdoor accuracy is very low. 
* 14/01/24 [5 hours] Changing code to use CIFAR10 using own dataset wrapper: accuracy reaches 86.2% centralised on epoch 15. Look at alternative datasets similar size to CIFAR10
* 15/01/24 [4 hours] Implement Chaoyang dataset: accuracy is high but some images might be mislabeled and not enough images for each class.
* 16/01/24 [3 hours] Research solution to attack: server could prune neurons used by backdoor. Find other coloured datasets.
* 17/01/24 [3 hours] Implement fairface dataset: accuracy is not high enough. Implement NWPU-RESISC45 Dataset: Accuracy reached 50%.
* 18/01/24 [2 hours] Attempt different models and hyperparameters: did not change accuracy much
* 19/01/24 [3 hours] Improve attack accuracy while maintaining main task's
* 22/01/24 [3 hours] Change preprocessing of data: accuracy reached 70%
* 23/01/24 [3 hours] Implement FedAvg that considers the size of the client's dataset.
* 24/01/24 [2 hours] Look for different datasets which includes sesitive data: found blood cell dataset
* 26/01/24 [4 hours] Research Residual Block on ResNet. Change preprocessing and model to resnet18: accuracy reached 89% on round 54 for NWPU  dataset. Attack on CIFAR 10 on every round (8 adversaries, 25 benign): backdoor acc goes from 100% to a min of 65% back to 94%
* 27/01/24 [2 hour] Calculate standard deviation and mean of dataset images to Normalise them: accuracy reached 85% on NWPU dataset.
* 28/01/24 [3 hours] Implement federated learning on blood cell dataset with 20 clients: Accuracy reaches 40.3% on round 45 (no attack). Adjust learning rate to 0.1: accuracy reaches 72.7% accuracy on round 43 (no attack).
* 29/01/24 [3 hours] Client updates are the difference, not the weight values: difference between test and train accuracies increased. Accuracy with NIH dataset is still <80%: will not use
* 30/01/24 [1 hour] Change server code to select 30 clients: accuracy reaches 86.7% accuracy on round 100 (no attack) 
* 31/01/24 [4 hours] Read papers about solutions: most solutions are adopted by the server. Read papers about backdoor attacks. Implement changes on code.
* 01/02/24 [5 hours] Read more papers: clients can be involved though voting. Backdoor accuracy does not stay at 100%
* 02/02/24 [3 hours] Change attack to following Bagdasaryan et. al.: backdoor oscillates from 0% to 100%
* 03/02/24 [4 hours] Change hyperparameters of attack: accuracy does not reach 100% on round one 
* 04/02/24 [6 hours] Change attack to use server learning rate instead of dataset sizes for aggregation. Backdoor attack on CIFAR10 affects main task accuracy. Move files to stlinux12, python and cuda version are not updated. 
* 05/02/24 [5 hours] Read paper about solution to attack which changes the learning rate based on the agreement of client updates. Tweak attack code to be achieve high backdoor accuracy while maintaining main task accuracy: the attack works better when it is carried out later
* 06/02/24 [5 hours] Attack on every round after round 50 with 11 adversaries: Attack reaches 100% accuracy but main task reduces from ~70% to ~15%. Attack once after round 50 with 1 adversary: attack reaches >90% then decreases slowly and main task accuracy is 10% less
* 07/02/24 [3 hours] Comiling defenses I read into presentation. Reflecting on my own solution. Changing ratio of clean vs tampered images to increase attack accuracy while going unnoticed: 70% is a good middle point.
* 09/02/24 [3 hours] Implement one-shot attack
* 11/02/24 [3 hours] Rerun experiments to show in the meeting: Google Colab closed my runtime several times before I could finish it
* 13/02/24 [2 hours] Read papers about solutions: My solution could involve pruning neurons and voting of clients
* 14/02/24 [1 hours] Attempt to improve accuracy of one-shot attack by changing the hyperparameters.
* 15/02/24 [4 hours] Change code to be able to work with an older version of Pytorch. Manage dependency issues. 
* 16/02/24 [3 hours] Researching pruning defenses.
* 17/02/24 [3 hours] Adjusting hyperparameters of one-shot attack.
* 18/02/24 [2 hours] Researching pruning defenses.
* 19/02/24 [1 hour] Change cifar model hyperparameters to "FL attack backdoor mechanism": model accuracy is improved, takes 200 rounds
* 20/02/24 [6 hours] Implementing different loss function for one-shot attack.
* 21/02/24 [3 hours] Run one-shot attack several times and adjust hyperparameters. Compile defense approaches into slides and design mine. 
* 22/02/24 [5 hours] Implement code that reads the average neural activation of each neuron in the last convolutional layer of the model - this is the first step to implement the neuron pruning defense.
* 23/02/24 [4 hours] Plot results from several runs of code. Implement changes from code that raches 90% into mine.
* 24/02/24 [4 hours] Refactor code to improve structure and quality.
* 25/02/24 [3 hours] Refactor code, fixing bugs.
* 26/02/24 [6 hours] Reading papers about other solutions.
* 27/02/24 [4 hours] Reading papers, fixing bugs, implementing changes on model for CIFAR10: accuracy seems to remain too low.
* 28/02/24 [2 hours] Reading more papers!
* 29/02/24 [4 hours] Finetuning model replacement attack on blood cell dataset and on CIFAR10: Seems good on CIFAR10 when it is done once, but does not reach same accuracy when it is repeated 10 epochs later.
* 01/03/24 [6 hours] Reading papers, developing my own defense strategy. Finetuning replacement attack on blood cell dataset.
* 02/03/24 [2 hours] Fixing bugs in one-shot attack.
* 03/03/24 [2 hours] Understanding math behind hypergradient based backdoor removal.
* 04/03/24 [8 hours] Implementing backdoor removal and understanding source code. Adapting one-shot attack.
* 05/03/24 [11 hours] Fine-tuning one-shot, implementing solution
* 06/03/24 [9 hours] Fixing bugs in solution: it now partially removes backdoor from dataset I produce
* 07/03/24 [12 hours] Solution seems to work for my problem. Fixing bugs and fine tuning it to remove backdoor to at most 10% while preserving accuracy.
* 08/03/24 [10 hours] Collecting results and finding correct values to classify poisoned model. Implementing second part of defese: detection.
* 09/03/24 [7 hours] The detection showed bug: the results were collected on one run of the algorithm, second run gives completely different results.
* 10/03/24 [15 hours] Taking measurements. Fixing bug inhypergradient calculation: gives insconsistent results. Root cause seems to be not calling model.eval()
* 11/03/24 [10 hours] Fixing bug and adjusting parameters. Taking measurements and finding threshold value. Writing dissertation.
* 12/03/24 [11 hours] Find threshold to distinguish between a clean model and a poisoned one. 
* 13/03/24 [12 hours] Implement feature that detects and removes attackers. Gathering more data.
* 14/03/24 [10 hours] Running defense during the training phase, taking measurements.
* 15/03/24 [7.5 hours] Deeply understanding maths behind solution. Run experiments. Write dissertation 
* 16/03/24 [9.5 hours] Running experiments. Adapting defense to work on the blood cell dataset. Writting dissertation.
* 17/03/24 [11 hours] Running experiments, refactoring code. Writting dissertation.
* 18/03/24 [11 hours] Writing dissertation and cleaning code.
* 19/03/24 [13 hours]  Writing dissertatio
* 10/03/24 [12 hours]  Writing dissertatio
* 21/03/24 [14 hours]  Writing dissertatio
