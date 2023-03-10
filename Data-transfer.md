# 1. Using scp (secure copy) command

[scp](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) is a unix utility that you can securely copy your files and directories between two local/remote locations.

![image](https://user-images.githubusercontent.com/126822453/224376815-920e35f7-f302-47e0-86c7-16467a4701f7.jpeg)

You can use scp command by using - 

```
scp [option] [HOST ADDRESS]:[FILEDIRECTORY] [DESTINATION ADDRESS]:[FILEDIRECTORY]
```

Here are two scp command example

"I (**tuc289**) am trying to transfer a file called "**sample1.fastq**" from my "**~/scratch**" directory in Roar (remote host, **submit.aci.ics.psu.edu**) to local directory("**~/Download**")"

```
scp tuc289@submit.aci.ics.psu.edu:~/scratch/sample1.fastq ~/Download
```

"I (**tuc289**) am trying to transfer a **directory** called "**metagenomics**" from my "**~/scratch**" directory in Roar (remote host, **submit.aci.ics.psu.edu**) to local directory("**~/Download**")"

```
scp -r tuc289@submit.aci.ics.psu.edu:~/scratch/sample1.fastq ~/Download
-r : recursive, indicating directory and files in the directory
```

# 2. Using Roar portal

<img width="612" alt="image" src="https://user-images.githubusercontent.com/126822453/224379594-c5009bcb-ad31-4f41-8d7e-e6038c0013fd.png">

1. Go to "portal2.aci.ics.psu.edu"
2. Click "Files" and select a location you want to upload/download your file(s)

<img width="613" alt="image" src="https://user-images.githubusercontent.com/126822453/224379820-f1d95e23-bb9e-4696-94bf-060cbee1e075.png">

3. You can navigate folders, upload, and download files to/from the Roar. 
