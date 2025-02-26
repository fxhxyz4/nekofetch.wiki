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
    export CONFIG_PATH=/path_to_config.json 
    ./path_to_file/nekofetch-linux --config $CONFIG_PATH
```

#

+ <ins>**Example in fish:**</ins>
+ **sudo nano ~/.config/fish/config.fish**
+ **in the last line of config.fish:**
```bash
    set -x CONFIG_PATH $HOME/Desktop/dev/nekofetch/config/default.json
    $HOME/Desktop/dev/nekofetch/build/nekofetch-linux --config $CONFIG_PATH
```

## **🍎 OSX Installation**



## **🖥️ Windows Installation**

