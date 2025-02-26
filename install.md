## __Installation__

+ #### **[Download release for your os](https://github.com/fxhxyz4/nekofetch/releases).**
+ #### **[Check OS support](https://github.com/fxhxyz4/nekofetch/wiki/os).**

## **🐧Linux Installation**
+ <ins>**Example in bash:**</ins>
+ **sudo nano ~/.bashrc**
+ **in the last line of bashrc:**

+ **version without custom config:**
```bash
    path_to_file/nekofetch-linux
```

#

+ **version with custom config:**
+ **in the last line of bashrc:**

```bash
    export CONFIG_PATH=/path_to_config.json ./path_to_file/nekofetch-linux
    $CONFIG_PATH
```

#

+ <ins>**Example in fish:**</ins>
+ **sudo nano ~/.config/fish/config.fish**
+ **in the last line of config.fish:**
```bash
    set -x CONFIG_PATH $HOME/path_to_config/config.json
    set -x START_NEKO_PATH $CONFIG_PATH build/nekofetch-linux
    $START_NEKO_PATH
```

## **🍎 OSX Installation**



## **🖥️ Windows Installation**

