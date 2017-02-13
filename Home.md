Welcome to the Android-NDKExample wiki!

If you are an Android Developer and loves C/C++, Working with C/C++ is pretty easy, first of all we need to install the next packages required to configure the NDK support:


![](https://i.stack.imgur.com/6v6XG.png)



When this packages are already installed go to your local.properties and add the path to the NDK :+1: 

> sdk.dir=C\:\\Users\\jorgesys\\AppData\\Local\\Android\\Sdk
> ndk.dir=C\:\\Users\\jorgesys\\AppData\\Local\\Android\\Sdk\\ndk-bundle

Then you are ready to work with C/C++!


In your proyect you can start by creating the file for your native library:

![](https://i.stack.imgur.com/T2Rn9.png)

Then you can call the library at the start of your application:

  ` static {
        System.loadLibrary("native-lib");
   }`

and make a registration of a method implemented by the library:

`public native String stringFromJNI();`


Example:

`public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
   
    public native String stringFromJNI();
    public native String stringCopyright();
    
    static {
        System.loadLibrary("native-lib");
    }
}`

