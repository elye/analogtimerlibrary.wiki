# Analog Timer Widget for Android
## What It Is
A Timer, that has a single hand and tick as below

![Timer Image](http://static.wixstatic.com/media/d748c3_2a0bc7169e8f4e5283aead6396040476.gif)

## Features / Usage

1. Include `AnalogTimerView` in your layout file.
```xml
<myxml>
   <someElement />  
</myxml>
```

    ```<<com.elyeproj.analogtimerlibrary.AnalogTimerView
         android:id="@+id/myTimer"
         android:layout_width="match_parent"
         android:layout_height="match_parent"/>>```

2. Instantiate the `AnalogTimerView` in your Activity/Fragment.

    `AnalogTimerView analogTimerView = (AnalogTimerView)findViewById(R.id.myTimer);`

3. Start the Timer by

    `analogTimerView.startTimer();`

4. Stop the Timer by 

    `analogTimerView.stopTimer();`

## Requirement
Android SDK API Version 16 and above.

## Importing the Library
On your project `build.gradle`, add

    repositories {
        maven {
            url 'https://dl.bintray.com/elye-project/maven'
        }
    }

On your module `build.gradle`, add

    dependencies {
        compile 'com.elyeproj.libraries:analogtimerlibrary:1.0.0'
    }

## Licence

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this work except in compliance with the License. You may obtain a copy of the License in the LICENSE file, or at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.