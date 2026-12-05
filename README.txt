1. Make a free GitHub account and create a new repository (private is fine).
2. Upload everything in this folder, keeping the structure,
   including the hidden .github folder (on github.com: Add file > Upload files, drag the folders in).
   If the .github folder won't upload, use Add file > Create new file, type
   .github/workflows/build-ipa.yml as the name and paste in that file's contents.
3. Open the Actions tab, choose "Build IPA", press Run workflow.
4. When it finishes (about 5-10 minutes), open the run and download the
   "LeftEarBoost-ipa" artifact. Unzip it to get LeftEarBoost.ipa.
5. The .ipa is unsigned. Install it with your sideloading method, which signs it with your Apple ID.
