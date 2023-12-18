| Name| Description                                           | type   | Default                      | Options |
| ------ |-------------------------------------------------------|--------|------------------------------|------ |
| labelsRendering | Change the rendering style of labels                  | String | 3D TextSprite                | "2D", "3D TextSprite", "3D TextWebGlFont"  |
| labelsStructure | Select the structure of the label to display          | String | "Name","Type","Value","Unit" | "Name","Type","Value","Unit"  |
| labelsCharacterFont | Change the characters of the labels                   | String | Serif                        | "Arial", "Serif", "Sans-serif" |
| labelsOrientation | Change the orientation of layers label                | String | Sticky                       | "Sticky", "Free"|
| labelsSize | Change the size of the labels                         | String | Medium                       |"Small", "Medium", "Large" |
| labelsColor | Change the color of the labels                        | String | #000000                      | - |
| labelsBold | Bold or not the labels                                | Boolean | True                         | -|
| labelsItalic| Italicize or not the labels                           | Boolean | False                        | -|
| displayLabelsUnits | Display or not the units of labels                    | Boolean | True                         | -|
| displayLabels | Display or not the labels                             | Boolean | True                         | -|
| displayAllLabels | Display or not all labels                             | Boolean | False                        | -|
| displayMetricSpheres | Display or not metric spheres                         | Boolean | True                         | -|
| displayValuesOnSphereHover | Display or not min, med, high values on spheres hover | Boolean | False                        | -|
| cameraOptions | Select camera vew options                             | String | "Fit"                        |"Fit", "Top", "Flat"|
| frameShape | Change the frames style                               | String | Rectangle                    |"Rectangle", "Dynamic" |
| frameBackgroundColor | Change the frame background color                     | String | #FFFFFF                      | - |
| frameOpacity | Change the frame opacity                              | Number | 0.5                          | - |
| framePadding | Change the frame padding                              | Number | 2                            | - |
| frameLineColor | Change the frame line color                           | String | #000000                      | - |
| frameLineWidth | Change the frame line width                           | Number | 0.5                          | - |
| animateFrameDashedLine | Enable or disable frame line animation                | Boolean | False                        | - |
| frameDashLineSize | Change the frame dash line size                       | Number | 3                            | - |
| displayFrames | Display or not the frames                             | Boolean | True                         | -|
| displayFramesLine | Display or not the frames Line                        | Boolean | True                         | -|
| displayFramesBackground | Display or not the frames background                  | Boolean | False                        | -|
| displayFramesArrow | Display or not the frames arrows                      | Boolean | True                         | -|
| dynamicColorShades| Change the behavior of colors to be static or dynamic | Boolean | True | - |
| colorShadesDepth| Change the numbers of steps before achieving a color              | Number| 100 | - |
| bicolorDisplay| Switch between a gradient made of 3 colors or 2 colors              | Boolean| False | - |
| metricMagnifier | Resize the metrics                                    | Number | 10                           | -  |
| palindromeSize | Resize the palindrome                                 | Number | 3                            | -  |
| displayLayersMode | Configure the layers mode                             | String | dynamic                      | -|
| layerBehavior | Change the rendering color behavior of layers                          | String | ranges                       | "static", "dynamic", 'ranges', 'dynamicRanges' |
| layerMidColor | Change the layer mid color                            | String | #DFDF0B                      | - |
| displayLayers | Display or not the layers of palindrome               | Boolean | True                         | -|
| layerStatusControl | Resize the metrics                                    | Boolean | True                         | -|
| lineOpacity | Change the line opacity                               | Number | 1                            | -  |
| lineWidth | Resize the line width                                 | Number | 0,5                          | -  |
| lineColor | Change the line color                                 | String | #000000                      | - |
| displaySides | Configure the sides mode                              | String | dynamic                      | -|
| mainAppColor | Change the main app color                             | String | #00FF06                      | - |
| subAppColor | Change the sub app color                              | String | #9FC5E8                      | - |
| displaySides | Display or not the sides of palindrome                | Boolean | True                         | -|
| gridSize | Resize the grid                                       | Number | 100                          | -  |
| gridDivisions | Define the divisions of the grid                      | Number | 100                          | -  |
| displayGrid | Display or not the grid of the plan                   | Boolean | True                         | -|
| zPlaneInitial | Resize the initial zplane                             | Number | 0                            | -  |
| zPlaneHeight | Resize the height zplane                              | Number | 40                           | -  |
| zPlaneMultilayer | Resize the multilayer zplane                          | Number | -20                          | -  |
| status color low | Change low status color                               | String | #319b31                      | - |
| status color med | Change med status color                               | String | #f3c60a                      | - |
| status color high | Change high status color                              | String | #ff0000                      | - |
| sphereColorLow | Change low status color of spheres                    | String | #319b31                      | - |
| sphereColorMed | Change medium status color of spheres                 | String | #f3c60a                      | - |
| sphereColorHigh | Change high status color of spheres                   | String | #ff0000                      | - |
| statusRangeLow | Resize low status range                               | Number | 0                            | -  |
| statusRangeMed | Resize med status range                               | Number | 33                           | -  |
| statusRangeHigh | Resize high status range                              | Number | 66                           | -  |
| data | The data we analyze                                   | Json   | Default json data            | -|
| benchmark | Test the application performance                      | String | "Inactive"                   | "Active", "Inactive"|
| testDuration | Change the duration of benchmark test                 | Number | 1                            | -|
| mockupData | Make dynamic the data                                 | Boolean | True                         | -|
| basicAndWorkers | test Palindrome.js with and without web workers       | Boolean | True                         | -|
| clearHistory | clears tests history when it is set to true           | Boolean | False                        | -|
| showResultsHistory     | show history pop up when it is set to true            | Boolean | False                        | -|
| webWorkers     | enable or disable web workers enhancement             | Boolean | False                        | -|
| resourcesLevel     | amount of CPU web workers can use                     | Range  | 50%                          | -|