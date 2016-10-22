## The most important problems that I faced during the writing code for the project were the following problems:

### 1. Storing images
* **Situation:** Storing images in the database leaded to a fast increase in its size.
* **Task:** Prevent saving images in the database.
* **Action:** I decided to to save in the database only links on the image in the Internet and upload images to Cloudinary cloud storage (http://cloudinary.com). I studied its API and added to the program the ability to upload images there.
* **Results:** The database occupies a small size.

### 2. Create beautiful design of the program
* **Situation:** I use the WF, which has awful-looking standard controllers.
* **Task:** Make a beautiful design of the program.
* **Action:** I decided to use a Material design in me program and download needed libraries.
* **Results:** As a result, users see beautiful form with lovely buttons:![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1477140292/%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D0%B86_skftop.png)

### 3. Make filtering and sorting products in a good manner
* **Situation:** First, in order to sort products, I had to extract from the database list of all the products and sort or filter it in C# code.
* **Task:** Improve performance when extracting products from the database.
* **Action:** I decided to write a stored procedure in the database that takes parameters for sorting and filtering products, and returns a list of sorted and filtered products:![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1477140030/%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D0%B84_ehhrsz.png)
* **Results:** Improved performance of operations.

### 4. What to do when there is no internet connection
* **Situation:** The program downloads the image from the cloud environment.
* **Task:** User should be able to use program without internet connection.
* **Action:** I decided to set default imege of products or dishes when there is no Internet connection.
* **Results:** When there is no internet connection user sees standard images:![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1477143470/%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D0%B80_s2jg3c.png)

### 5. Upload pictures from the Internet
* **Situation:** There was an issue during downloading images for products in a separate thread with minimal delays during creation and starting of this thread. After user quickly clicked on the Load button, he saw the delay in the program.
* **Task:** Implement image uploading in a separate thread without delays in the program.
* **Action:** I decided to use a background worker to create and start it in a new thread.
* **Results:** At fast Clicking on the buttons to download new products no delays in the program and images download in a separate thread.
