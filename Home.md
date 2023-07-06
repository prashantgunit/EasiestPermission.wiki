Welcome to the EasiestPermission 

**Step1:** Add it in your root build.gradle at the end of repositories:

`allprojects {
		repositories {
			maven { url 'https://jitpack.io' }
		}
	}`

**Step2:**  Add the dependency

`dependencies {
	        implementation 'com.github.prashantgunit:EasiestPermission:0.1.0'
	}`