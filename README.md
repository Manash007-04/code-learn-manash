Assuming you meant Git (and typed "goit" by mistake), here is exactly what Azure Repos is and how the two connect.

1. What is Git?
Think of Git as a high-tech "Save Game" system for programmers.
When you write code, you don’t want to just overwrite your files every time you make a change (because what if you break something?). Git sits on your computer, tracks every line of code you change, and lets you take "snapshots" of your progress. If your code breaks tomorrow, you can instantly roll back to yesterday’s snapshot.  
Microsoft Learn

2. What are Azure Repos?
If Git lives on your local computer, Azure Repos is a giant, secure cloud storage folder created by Microsoft where you put those Git snapshots. It’s like Google Drive or Dropbox, but specially made for code.

Repo is just short for Repository (which is a fancy word for a project folder).

Azure Repos is part of Azure DevOps, a suite of tools used by companies to build software.  
GeeksforGeeks

3. How are they connected?
The easiest way to understand their connection is through an analogy:

Git is the Camera 📷 (It captures the snapshots of your code on your laptop).
Azure Repos is Instagram 📲 (The online platform where you upload and store those snapshots so your team can see and work on them).

How it works in real life:
You write code on your laptop.

You use Git to package that code up into a local "commit" (a snapshot).  
Microsoft Learn

You "Push" it to Azure Repos over the internet.

Once your code is sitting up in Azure Repos, your teammates can use Git on their computers to download your changes, add their own code, and push it back up. It keeps everyone organized and prevents people from accidentally overwriting each other's work!  
Microsoft Learn
