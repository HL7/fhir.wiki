For Windows users, TortoiseGit provides a Windows Shell Interface for git. This topic provides documentation for getting started committing to the FHIR spec with the TortoiseGit client.

First, download and install the latest TortoiseGit: https://tortoisegit.org/download/

# Create a Local Clone
Once you have the TortoiseGit client installed, you'll need to clone the FHIR repository locally. A _clone_ is a local copy of the repository that you can use. Git is a _distributed_ source control system, which means that each copy of the repository can manage it's own set of changes.

> NOTE: For SVN users that already have a local checkout, do not clone into that directory. Instead, create a new directory for the Git clone.

To clone the repository, first, copy the repository URL from the main page of the [repository](https://github.com/HL7/fhir):

![FHIR Clone or Download Dialog](images/fhir-clone-or-download-dialog.png)

Next, decide where you want the repository locally, right-click on the folder you've chosen and select "Git Clone..." to display the Clone dialog:

![FHIR TortoiseGit Clone Dialog](images/fhir-tortoisegit-clone-dialog.png)

Note that this will create a sub-folder with the same name as the repository (_fhir_ in this case), so if you've already created a folder called FHIR and that's where you're cloning, you'll end up with two FHIRs in your path. For example, to clone the repository above, I right-clicked on the "C:\Users\Bryn\Documents\Src\HL7" folder, and the repository will be cloned into a new sub-directory: "C:\Users\Bryn\Documents\Src\HL7\fhir".

Accept all the default options here and just click okay, and the TortoiseGit client will create the local clone.

# Making and Committing Changes on a Feature Branch


