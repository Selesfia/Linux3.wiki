# ChatGPT

## OpenAI Translator
Download OpenAI Translator from this [website.](https://www.kocpc.com.tw/archives/482936) (Choose the github one)
![](https://github.com/Selesfia/Linux3/blob/main/14.png) <br>

Go to your Chrome Settings, and unpack the extension. Go [here](https://platform.openai.com/account/api-keys) to get your API Key. And you should be able to use the translator. 

## ChatGPT Line
The ChatGPT LINE chatbot mainly uses the OpenAI API to connect with the LINE Messaging API, and can directly chat with the strongest ChatGPT AI intelligent assistant in history through the LINE chat software at any time.
[This](https://mrmad.com.tw/chatgpt-line-robot-creation-teaching) website contains the full step to connect ChatGPT with Line.
1. Go to [Line](https://developers.line.biz/en/) developer web and sign in with your Line account.
![](https://github.com/Selesfia/Linux3/blob/main/16.png) <br>
Go back to the previous and at product section click `Messaging API`. 
![](https://github.com/Selesfia/Linux3/blob/main/18.png) <br>
2. At create new channel, input the below information:
* Channel type ：Messaging API
* Provider ：My Provider
* Company or owner’s country or region : Taiwan
* Channel icon ：[Download ChatGPT icon](https://mrmad.com.tw/wp-content/uploads/2023/02/chatgpt-logo.png)
* Channel name ：ChatGPT AI Assistant
* Channel description：ChatGPT
* Category ：Anything 
* Subcategory ：Anything
* Email address ：your email address that you use to log in with Line
Go to messaging api setting and issue the channel access token.

3. Apply ChatGPT API token
Go to this [website](https://platform.openai.com/account/api-keys) to get your API Keys. 

4. Connect GitHub with Line
 * Sign in [GitHub](https://github.com/)
 * Go [here](https://github.com/memochou1993/gpt-ai-assistant) and directly forked the repository.
 * Go to [Vercel](https://vercel.com/) and start deploying. Sign in with your GitHub account.
 * After finish, import your GitHub repository on Vercel, finish setting up the gpt ai assistant.
5. Set Up The Project
 * OpenAI Key Setting
Name：OPENAI_API_KEY <br>
Value：paste OpenAI  ChatGPT Keys <br>
 * LINE Channel Access Token
Name：LINE_CHANNEL_ACCESS_TOKEN <br>
Value：set value to LINE channel access token <br>
 * Setting
Name：LINE_CHANNEL_SECRET <br>
Value：set the value to LINE Channel Secret <br> 
Here is how to get the Line Channel value, open Line and enter Basic Setting page. Scroll down to find the `Channel Secret`, copy the values. After completing the setting of the three environment variables, check whether "OPENAI_API_KEY, LINE_CHANNEL_ACCESS_TOKEN, LINE_CHANNEL_SECRET" appears in the list, and finally press "Deploy" to start the deployment. Click directly into the first DEPLOYMENT link and Copy the URL (Domains), such as "https://gpt-ai-assistant-xxxxx.vercel.app" (xxxx is the account name is different for each person). 
6. Return to Line Messaging API Page
Find the Webhook URL setting of Webhook settings, click the "Edit" button, and paste "https://gpt-ai-assistant-xxxxx.vercel.app" directly, reminding that the path of "/webhook" is added at the end of the URL and finally click the "Update" button to apply. After completing the setting of the Webhook URL, click "Verify" to check whether the call is successful. Only Success means that the URL is entered correctly. If other errors are displayed, it means that the URL you copied or the path has not been filled in completely. 
7. Final Adjusment
Enable WebHook and allow bot to join class.

## Automatically Generated Subtitle
[Reference](https://github.com/tomchang25/whisper-auto-transcribe) <br>
```
$ wget https://repo.anaconda.com/miniconda/Miniconda3-py310_23.1.0-1-Linux-x86_64.sh` to install miniconda
$ bash Miniconda3-py310_23.1.0.1-Linux-x86_64.sh
$ root/miniconda3/bin/conda config --set auto_active_base false
```
## Setup Anaconda
`$ vim .bashrc`
```
# .bashrc

# User specific aliases and functions

alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

# Source global definitions
if [ -f /etc/bashrc ]; then
        chmod 777 /etc/bashrc
        /etc/bashrc
fi

export PATH=$PATH:/root/miniconda3/bin
```
`$ source .bashrc ` <br>
`$ conda init` <br>
`$ conda create -n mypython3.10 python=3.10` <br>
`$ bash` <br>

## Whisper-Auto-Transcribe
`$ yum install git ` <br>
`$ git clone https://github.com/tomchang25/whisper-auto-transcribe.git` <br>
`$ cd whisper-auto-transcribe` <br>
`$ pip install -r requirements.txt` <br>
`$ pip install git+https://github.com/openai/whisper.git` <br>
`$ pip install gradio` <br>

## Video Tool
`$ sudo yum install ffmpeg ffmpeg-devel` <br>
`$ pip install spleeter` <br>
`$ pip install pysubs2` <br>