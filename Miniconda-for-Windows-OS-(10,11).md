To set up Miniconda and a Python environment on Windows 10/11, you can follow these steps:

# Install Miniconda

1. Visit the Miniconda website: https://docs.conda.io/projects/miniconda/en/latest/

2. Download the Miniconda3 Windows 64-bit installer for your Windows version.

    ![miniconda_web.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_web.png)

3. Run the Miniconda Installer executable that you downloaded, and follow the installation steps using the recommended settings:

    ![miniconda_step1.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step1.png)

4. Click "Next" to start the installation.

    ![miniconda_step2.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step2.png)

5. Read and accept the license agreement, then click "Next."

    ![miniconda_step3.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step3.png)

6. Choose the "Just Me" option and click "Next."
    
    ![miniconda_step4.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step4.png)

7. Select the installation location (it's recommended to keep the default) and click "Next."

    ![miniconda_step5.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step5.png)

8. The installation will proceed.

    ![miniconda_step6.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step6.png)

9. The installation is complete.

    ![miniconda_step7.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/miniconda_step7.png)

- After the installation is complete, open the "Anaconda Prompt (miniconda3)" program and follow next steps below to use Miniconda 3.

# Create a conda environment

Environments allow you to have multiple sets of Python packages installed at the same time, making reproducibility and upgrades easier. You can create, export, lis, remove and update environments that have different versions of Python and/or packages installed in them. To create a Conda environment, follow these steps:

1. Open the "Anaconda Prompt (miniconda3)" from the Start menu or the shortcut created during the installation.

    ![prompt1.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt1.png)

    <div class="info-box">
    <p><strong>Anaconda Prompt</strong></p>
    <p>Anaconda Prompt (miniconda3), for example, the default working directory can be your <code>C:\Users\<user_name></code></p>
    </div>

    ![prompt2.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt2.png)

2. Navigate to workshop materials repository. For example, if you have downloaded the **CIC_Carpentries_Python** respository and extracted folder in your `Desktop` directory, you could type the following commands in Anaconda Prompt.

    ```bash
    cd Desktop
    cd CIC_Carpentries_Python-master
    ```

    ![prompt3.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt3.png)

    !!! info "Conda environment" 
        You can create a conda environment for this workshop using the supplied `environment.yml` file which specifies the Python version and required packages.

3. To install the environment on any platform, type:

    ```bash
    conda config --set channel_priority strict
    conda env create --file environment.yml
    ```
    ![prompt4.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt4.png)

    !!! warning "Conda environment"
        This step may take a longer time to download files and finish the package installation.

    !!! info "Conda channel"
        In the context of Conda, a "channel" refers to a repository or collection of packages and libraries that can be used to install software packages into your Conda environments. Setting `channel_priority` to strict in your Conda configuration can help ensure that Conda resolves dependencies in a way that prioritises the channels specified in your environment file. Remember to run this command before creating your Conda environment if you want to enforce strict channel priority. More information is available [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-channels.html).

    ![prompt5.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt5.png)

4. To activate the `CIC_Carpentries_Python` environment, type:

    ```bash
    conda activate cids-workshop
    ```

    ![prompt6.png](https://github.com/CurtinIDS/CIC_Carpentries_Python/blob/solutions/pictures/prompt6.png)
