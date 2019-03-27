Below are the detailed guidelines for submitting your work. Only work that is submitted can be judged. Ask any of the volunteers at the event and they can help with your submission questions.

# GitHub submission repository
* All work for the HealthHack must be submitted to a GitHub repository.
* After the start of the hackathon, your team will be given a codename by the organizers. You must create a new GitHub repository using this codename for your submission, and all work for your submission must be contained in this repository.
* You have 24 hours between the creation of your submission repo on GitHub and the last commit. Pushing any commit to your submission repository more than 24 hours after its creation will lead to your submission being disqualified.

Example of a valid submission:
* New repository created using the team codename
* March 30th @ 13:12: First commit
* March 31st @ 13:09: Last Commit 

Example of submission that will be disqualified:
* Using a a pre-existing GitHub repository; OR
* March 30th @ 13:12: First commit
* March 31st @ 13:13: Last Commit

You can find an example of a good submission repository here: [https://github.com/remiconnesson/sleepy_banach](https://github.com/remiconnesson/sleepy_banach)

If you are new to GitHub, we recommend you watch the following two videos:

* [How to Use GitHub, by Siraj Raval](https://www.youtube.com/watch?v=Loav1kbA640)
* [Github Tutorial For Beginners, by LearnCode.academy](https://www.youtube.com/watch?v=0fKg7e37bQE)

There will also be a lot of people at each site that can answer questions regarding how to use GitHub.

Your trained models can be saved somewhere other than your submission repo. However, your submission repo must include instruction on how to download the model. In addition, judges will verify the timestamp of upload and the last modification for the model.

# Installation instructions

Please provide clear instructions on how to install the software needed to run your project, so we can judge your work. We recommend the following:

* Write clear and detailed installation instructions.
* If you're using python, include a `requirements.txt` file with all package dependencies.
* If your team created a webapp, include a Dockerfile in your submission repo and push a Docker image to [Docker Hub](https://hub.docker.com). Deploy your application to make sure it works correctly (try [Render](https://render.com/)).
* If your submission uses old versions of Tensorflow or Pytorch, or if you are using a different library, you must make sure you work can be installed using a [nvidia-docker image](https://hub.docker.com/r/nvidia/cuda). Refer to [NVIDIA's documentation](https://docs.nvidia.com/deeplearning/dgx/index.html) for more information about using NVIDIA containers.

Here is an example of good installation instructions:

> 1. Start from nvidia-docker for tensorflow with python 3, image version 18.08
> 2. git clone this repo
> 3. Run `chmod +x install.sh`
> 4. Run `./install.sh`
> 5. Run `chmod +x train.sh`
> 6. Run `./train.sh`. This should take 10 hours on 1 Tesla P100

If your submission uses the latest conda and tensorflow / pytorch, your installation instructions might look like this:

> 1. Start with a clean pytorch install.
> 2. Run `conda install <deps>`
> 3. Run `pip install <deps>`
> 4. Run `ipython`
> 5. start by working with the following notebooks in order:
>     1. Notebook1
>     2. Notebook2
>     3. Notbooke3
> 6. Our submission is the results of Notebook3

Test your instructions from a fresh clone of your repository. You should be able to install the solution in under 10 mins. Complex instructions will lead either to a reduction in your final score or disqualification.

# Reproducing your results

We will be retraining your models to verify the results you claim. If you claim results better than the state-of-the-art, we should be able to reproduce those results. If you claim a 3% improvement, we should be able to observe a 3% improvement when we train the model on our side. **If we cannot reproduce your results, your submission will be disqualified.**

To make sure that we can reproduce your model, try to remove as much randomness from the training process as much as possible. For example:
* Provide a jupyter notebook showing the steps and strategy used to train your submission model.
* If you are using a script, provide the script used for training the final submission along with instructions on how to use it.
* If you used a random split for splitting between train and valid sets, save the random seed in your submission and export the split to a CSV file.

# Project description
Your submission repo must also include a brief description of your project. This information must be clearly written in your submission repo's README.md. Any changes to your project's README must be committed before the end of the 24-hour submission deadline. Pushing a commit to the README after the deadline will disqualify your project.

## Mandatory elements
There are three mandatory elements of a project description:
* Tagline: a one-sentence summary of the purpose of your project
* Summary: a brief paragraph summarizing your project's approach and results. Include at least one key argument why your project will have a positive impact.
* One-pager: a more detailed explanation of the interest and potential of your project. Remember, the jury will be composed of experts in AI and healthcare.

## Optional Elements
You might also choose to include additional elements that highlight the strength of your submission. Including one or more of these elements is entirely option, thought it might be instrumental in convincing the judges that your project deserves to be the global winner.
* Provide a video or presentation of your idea
* Provide case studies, market analysis, deployment strategies, or any other analysis that demonstrates the _realistic_ potential of your project to make the world a better place.

## Example
* **Tagline:** A new cost-effective way of doing data augmentation for medical images
* **Summary:** By doing SuperRandomTechnique with Exponential Shooting Stars <_be succinct and clear_> we managed to break state-of-the-art in 10 different categories with off the shelf training strategy and pre-trained models. It matters a lot because classical data augmentation strategies don't produce new realistic samples. _(link to articles proving this)._ For the type of data we trained on, the cost of one real sample is about 25000$ (_links to proof_), so this strategy can help spark innovation in the medical space and help spread health care in XXX as we will show in detail in our one-page article.

# Include an open-source license
Include an open-source license in your submission repository. If you don't know how to do this, please refer to [GitHub's documentation on adding a license to a repository](https://help.github.com/en/articles/adding-a-license-to-a-repository).

We recommend that teams use the "GNU General Public License 3.0" license.

# Presentation
Are you ready to apply your _Shark Tank_ skills? The final stage of the hackathon is presenting your project to a panel of judges. After the code submission deadline, your team will have 30 minutes to prepare a PowerPoint or Google Slides presentation. This presentation should include the project description details you included in your submission repo README. Your team will have 4 minutes to present, followed by 2 minutes of Q&A with the judges.

# Have Fun 😉
It's an exciting time to be alive, and you are already at the forefront of the AI revolution. So enjoy the ride!
