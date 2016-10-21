## How to install
* Download the latest release (setup file and source code).
* Open source code in Visual Studio and execute from SqlQueries folder all the database scripts in the following order: CreateDB – CreateTable – CreateProcs – Insert. 
* Close all connections to the database from a Visual Studio or SQL Management Studio, depending on where you performed scripts. 
* Install file RecipeBookSystem.Stup of HitHab release. Select some folder to install. 
* Open this folder. Find the file RecipeBookSystem.UI.exe.configs  and open it with notepad:
 ![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1476612785/im1_ev6ffq.png)
* Change the connectionString to one that matches your database:  
![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1476612791/%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D0%B8_c2bvvt.png)
* Change connectionString in App.config of RecipeBookSystem.UI project of solution in Visual Studio if  you want to run the program from there.
* If you have a problem with MaterialSkin library when you start a project in Visual Studio, download a new NuGet package in UI project of solution:
![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1476819719/i14_cimgpsh_orig_bon7gu.png)
* Do the same process with Cloudinary library in BL project:
![](http://res.cloudinary.com/dubbhhxmr/image/upload/v1476822965/%D0%97%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D0%B8_hph4hz.png)
* Running the program, it is advisable to leave data entry of test user(in LoginForm) who has already added a few recipes.
### Login: test@gmail.com Password: 1234