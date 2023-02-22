artoolkitX is supplied with three Android example apps. These are configured to use the compiled ARXJ library from the `SDK` folder. If you wish instead to use ARXJ from `Source/ARXJ/ARXJProj` so that you can make changes to ARXJ or step into it in the debugger while using the example apps, you will need to make some small changes in the example app configurations to reference the ARXJProj rather than the compiled library.

The changes are as follows:

In each of `Examples/2d tracking example/Android/AR2DTracking_Proj/settings.gradle`, `Examples/Square tracking example with OSG/Android/ARSquareTracking/settings.gradle`, and `Examples/Square tracking example/Android/ARSquareTracking/settings.gradle`:
1. In the line that looks like `include ':ARSquareTrackingExample'//, ':ARXJ'`, remove the `//` characters.
2. In the line that looks like `//project(':ARXJ').projectDir = new File('../../../../Source/ARXJ/ARXJProj/ARXJ')` , remove the `//` characters.

In each of `Examples/2d tracking example/Android/AR2DTracking_Proj/AR2DTrackingExample/build.gradle`, `Examples/Square tracking example with OSG/Android/ARSquareTracking/ARSquareTrackingExample/build.gradle`, and `Examples/Square tracking example/Android/ARSquareTracking/ARSquareTrackingExample/build.gradle`:
1. In the line that begins `implementation(name:'arxj-release', ext:'aar')`, insert `//` before the word `implementation`, i.e. "comment out" the line.
2. In the line that begins `//implementation project(':ARXJ')`, remove the `//` characters.

Then save and sync the projects' gradle files.