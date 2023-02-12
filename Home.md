# How to use themes in c# windows forms application
How to use ready-made themes without a license In desktop c# windows form applications

***

### Here is the way
* First download the desired library (IrisSkin)to use the themes of this link [iresskin download](https://www.sunisoft.com/suiskin/download)
* Open the application that works in the Visual Studio and then go to the toolbox and click right on ColorDialog then> choose item 
then n the dialog click brows and give the path of IresSkin.dll library
follow the steps as shown in the image
![...](https://github.com/Sultanibnkhalid/sakhir/blob/master/images/sk_f.JPG)

* after that Drag and drop the tool SkinEngin it will appear bellow.

![...](https://github.com/Sultanibnkhalid/sakhir/blob/master/images/sk_f_d.JPG)
* Now copy themes  files to the debug folder of the project Then copy the name of the theme you want with the extension and put it as shown in the code bellow.
`skinEngine1.SkinFile = "mp10green.ssk";`
* After that when the project will be excuted, you will face a  message for the  unlicense IrisSkin. This message can be eliminated through the following
Now use the code to make a thread to send the Enter-key value as follows
in  form1() function

` Thread thread = new Thread(Th_Exec);
            thread.Start();`

* function that thread will excute.

` private void Th_Exec()
        {
            Thread.Sleep(1000);
            SendKeys.SendWait("{ENTER}");
          
        }`

***

you will see your project with nice themes 
see full example [ from here](https://github.com/Sultanibnkhalid/text-editor-)