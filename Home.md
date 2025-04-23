### Welcome to the CircularProgress wiki!

## Add it in your root settings.gradle at the end of repositories:

<code> ```dependencyResolutionManagement 
{ 
repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) 
repositories {
 mavenCentral() 
 maven { url 'https://jitpack.io' } 
} 
} ```</code>

### Add the dependency

`dependencies {`
	        `implementation 'com.github.dips25:CircularProgress:v1.0-beta'`
	     `}`

### Use in XML

`<com.anim.circleanim.MyAnim`
        * `android:layout_width="80dp"`
*         `android:layout_height="80dp"`
*         `android:layout_centerInParent="true"`
*         `custom:startColor="@android:color/holo_orange_dark"`
*         `custom:secondColor="@android:color/holo_blue_dark"`
*         `custom:thirdColor="@android:color/holo_blue_dark"`
*         `custom:fourthColor="@android:color/holo_orange_dark"`
*         `custom:full="false"`
*         `custom:rotate="false"`
*         `custom:duration="700"`
*         `custom:clrbackground="@android:color/darker_gray"`
*         `android:id="@+id/my_anim"/>`


### Start in activity/fragment/dialog

 `var b = findViewById<MyAnim>(R.id.my_anim)`

 `var button = findViewById<Button>(R.id.start_anim)`

        `button.setOnClickListener {`

            `b.startAnim()`
        `}`


![Screen_recording_20250423_053736](https://github.com/user-attachments/assets/6ef0fd10-6593-4ad6-a739-f24df291cf57)
![Screen_recording_20250423_053615](https://github.com/user-attachments/assets/5637bf92-91f7-4983-b6f8-ada836b93def)
![Screen_recording_20250423_052956](https://github.com/user-attachments/assets/d6af7b9f-5ac7-4027-8cd2-970c41838b28)
![Screen_recording_20250423_052810](https://github.com/user-attachments/assets/9a1ab730-6f9b-4848-82b1-4ee93dc1842d)

