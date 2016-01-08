1. Download and install the [Docker Toolbox](https://www.docker.com/toolbox)
2. Set up a GitHub [personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/)
3. Open Kitematic on your Mac (it's installed with the Docker Toolkit), search for "Federalist", and click create:
  ![screen shot 2015-08-25 at 4 54 22 pm](https://cloud.githubusercontent.com/assets/170641/9479745/a901b31e-4b4c-11e5-87fa-327d71175808.png)
4. Click "Settings", paste your personal access token next to `GITHUB_TOKEN`, and click "Save"
  ![screen shot 2015-08-25 at 4 55 00 pm](https://cloud.githubusercontent.com/assets/170641/9479811/17cff04e-4b4d-11e5-9f2f-8bc68c385ed4.png)
5. Click "Home" and you'll see the log of Federalist starting up. (You may need to wait a minute for the application to start up.) Click the arrow next to "Web Preview" to open up Federalist in your browser:
  ![screen shot 2015-08-25 at 4 55 18 pm](https://cloud.githubusercontent.com/assets/170641/9479831/48fde22a-4b4d-11e5-96a3-27a71983ad9d.png)
6. You're now running Federalist in a local container and you can do all the things you'd usually do with it
  ![screen shot 2015-08-25 at 4 55 57 pm](https://cloud.githubusercontent.com/assets/170641/9479859/65358efc-4b4d-11e5-880d-ec855691736d.png)
  ![screen shot 2015-08-25 at 4 56 06 pm](https://cloud.githubusercontent.com/assets/170641/9479864/6c85e59e-4b4d-11e5-9fd6-a4e60c4b6136.png)
  ![screen shot 2015-08-25 at 4 56 09 pm](https://cloud.githubusercontent.com/assets/170641/9479865/6ebb3d64-4b4d-11e5-9949-87cb7b5b0d41.png)
7. **Bonus:** you can try our other branches of Federalist (useful for reviewing pull requests). Get the branch  name from GitHub:
  ![screen shot 2015-08-25 at 4 56 49 pm](https://cloud.githubusercontent.com/assets/170641/9479894/9d6f01cc-4b4d-11e5-90ac-f5e0d412c0f5.png)
8. Go back to "Settings" in Kitematic, set the `BRANCH` environment variable, and click "Save":
  ![screen shot 2015-08-25 at 4 56 57 pm](https://cloud.githubusercontent.com/assets/170641/9479943/dfe556a0-4b4d-11e5-937d-0848e2e93ec0.png)
9. Now on "Home", you'll see the log of the application checking out the branch and rebuilding. Give it a minute, then open the web preview:
![screen shot 2015-08-25 at 4 57 34 pm](https://cloud.githubusercontent.com/assets/170641/9479960/f99de6de-4b4d-11e5-9524-82afd15c4190.png)
10. You now have the application running with the new branch.
  ![screen shot 2015-08-25 at 4 57 46 pm](https://cloud.githubusercontent.com/assets/170641/9479984/1d6b6b4a-4b4e-11e5-986d-66d2f18f127b.png)
  ![screen shot 2015-08-25 at 4 58 09 pm](https://cloud.githubusercontent.com/assets/170641/9479988/1fca3c0e-4b4e-11e5-8094-002ce7431e14.png)
  ![screen shot 2015-08-25 at 5 00 26 pm](https://cloud.githubusercontent.com/assets/170641/9479990/21f76a38-4b4e-11e5-95c8-c1f25dfe770e.png)
