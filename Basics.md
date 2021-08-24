# 2 The Basics: Downloading and Using MOG

## 2.1 System Requirements
#### Operating Systems
+ Windows 10/8.x/7
+ Mac
+ Linux
#### Recommended Minimum Hardware
+ 1.3GHz or faster processor
+ 2 GB RAM or greater
+ 1024*768 screen resolution
#### Required Software
+ Java Runtime Environment 8 (or higher)
+ R 3.4 (or higher) [optional]

## 2.2 Download MOG
MOG is freely available to download from http://metnetweb.gdcb.iastate.edu/MetNet_MetaOmGraph.htm. Click the download button, and then download the .zip file. Unzip the downloaded file to get a .jar file, this is the MOG program. MOG’s source code is available at https://github.com/urmi-21/MetaOmGraph/.

## 2.3 Use a pre-compiled project
**It’s a lot easier to get started with an existing project**. So select and download a ready-to-go project from MOG [the same page that you download MOG from (http://metnetweb.gdcb.iastate.edu/MetNet_MetaOmGraph.htm)], there are several pre-compiled MOG projects to choose from. These are vetted projects, most containing public transcriptomics data of thousands of samples of RNA-Seq (from NCBI-SRA) or Affymetrix, and the sample metadata. Because we must rely on existing metadata we download from NCBI-SRA, the information about each sample is only as accurate and comprehensive as what the researchers entered. http://metnetweb.gdcb.iastate.edu/MetNet_MetaOmGraph.htm and download it. 

**IMPORTANT: Keep each of the three project files (the .mog file, the metadata file, and the data file) in the same directory [folder]** (It is OK to add other files to the folder). 


## 2.4 Start MetaOmGraph
**DOUBLE CLICK** on the .jar file icon.
After starting MOG correctly, MOG’s welcome dialog will be displayed on the screen.

<a id = "figure2"></a>

![welcome image](../wiki/Images/welcomEmpty.png)<br></br>
*Figure 2: MOG welcome dialog*


## 2.5 Troubleshooting.  @Sumanth Reddy this doesn't show up as a link

### 2.5.1 Cannot Start MOG on a MAC
Multiple conflicting Java versions on a MAC can create errors when starting MOG. To resolve this, you may need to remove all but the most recent Java versions.  Follow the below steps:

1. Open the terminal window (Press 'cmd' + 'space' to open spotlight search and type terminal, and press 'enter')
2. Copy paste the below commands in the terminal to remove all the Java versions:
   ```
   sudo rm -rf /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin 
   sudo rm -rf /Library/PreferencePanes/JavaControlPanel.prefPane 
   sudo rm -rf /Library/Application\ Support/Oracle/Java/
   sudo rm -rf /Library/Java/JavaVirtualMachines
   ```
3. Go to https://java.com/en/ to download and install Java.
4. MOG should now start without any problems.

### 2.5.2 "Not enough Memory" error when using MOG:
With large data sets, much memory is needed for a few operations such as PCA and t-SNE.  To increase the memory, run the MOG from the command line (in Windows) and the terminal (in MAC) using the command:

1. Open command prompt in Windows and terminal in MAC.
2. Point to the directory where MOG is present in the command prompt/terminal
3. Run the command: **java -Xms4g -Xmx6g -jar mog-1.8.2.jar**

mog-1.8.2.jar is the current default MOG file name; if you changed the file name, give that file name instead.

In the term "  -Xms4g -Xmx6g ": -Xms sets the initial memory and -Xmx sets the maximum memory.
4g represents 4 GB of initial memory; 6g represents 6 GB  maximum memory. 
We recommend xxxxx

@Sumanth Reddy  how much memory do you recommend? is it " -Xms4g -Xmx6g "
