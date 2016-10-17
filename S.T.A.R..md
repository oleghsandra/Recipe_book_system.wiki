## The most important  that I faced during the writing code for the project were the following problems:
### Uploading pictures from the Internet
* Situation: There was a problem to download images for products in a separate thread with minimal delays in the creation and starting of this thread. Because when a user quickly clicked on the button that loads a new product, he saw the delay in the program.
* Task: Provide image uploading in a separate thread without delays in the program.
* Action: I decided to use a background worker to create and start it in a new thread.
* Results: At fast Clicking on the buttons to download new products no delays in the program and images download in a separate thread.
