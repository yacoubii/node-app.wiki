## 1\. Implementing layers color dynamicity

**Filling layers with colours**

We calculated layer colour based on its status percentage: `Layer_Status = (total_current_values/total_max_values)*100`

We defined fours ranges : low, medium, high and very high and we colour each layer as follows :

If layer status value :

- ∈ \[0 ; 33%\[ ⇒ Green
- ∈ \[33% ; 66%\[ ⇒ Yellow
- ∈ \[66% ; 100%\] ⇒ Red

![image](uploads/bb1c343f9f2235afffa8b10d40b39fa1/image.png)

**Colouring the sides**

Each side colour is a gradient colour that goes from the previous lower layer colour to the next upper layer colour.

![image](uploads/fed67e8341ce0be169b65b4428217765/image.png)

### 2\. Creating coloured spheres for metrics

Each metric has four values : current, minimum, medium, and maximum

We display a sphere for each metric as follows :

If the metric (current value / max value) \* 100 :

- ∈ \[0 ; 33%\[ ⇒ Green
- ∈ \[33% ; 66%\[ ⇒ Yellow
- ∈ \[66% ; 100%\] ⇒ Red

## 2\. Layers metrics units

Layers can now support various types of behavior that can change metric units in the overall display of `Palindrome.js`:

- **Percent:** The values are represented as a percentage.
- **Normalized:** The values are normalized (L2 norm).
- **Absolute:** The values remain as they are without any relative scaling or percentages.

This configuration can be defined inside the data structure, like this:

```json
"requests": {
    "metrics": {
        /* metrics ... */
    },
    "layer": {
        "requests-layer": {
            "label": "Requests",
            "layerMetricsUnits": "percent"
        }
    }
}
```

Alternatively, it can be configured via Storybook configuration. Notably, the `layerMetricsUnits` field in the data structure is optional for a single explicit layer. You can also change the `layerMetricsUnits` Storybook control to affect all layers collectively.

![image](uploads/37a08dcc6faea5c35b3d142592ca1afb/image.png)

In the figure below, all layers are configured to have absolute values. Nevertheless, the second and the last layers are displayed in `normalized` and `percentage` units, respectively, as they are explicitly configured for these two layers in the data structure.

![image](uploads/d8523ba75998f463dfc5f8d6b78d4aad/image.png){width="616" height="457"}

## 3\. Layer color configuration

Additional options have been incorporated into the data structure, enabling the explicit configuration of layer colors. It is now possible to specifically configure the static, minimum (min), medium (med), and maximum (max) colors, as well as the colors for the corresponding spheres (static, min, med, max) within that particular layer.

```javascript
"Layer1": {
    "metrics": {
       // metrics...
    },
    "layer": {
        "Layer1-layer": {
            // other options...
            "mainColorStatic": "#319b31",
                    
            "layerColorLow": "#ffffff",
            "layerColorMed": "#f3c60a",
            "layerColorHigh": "#000000",
                    
            "sphereColorLow": "#ffffff",
            "sphereColorMed": "#f3c60a",
            "sphereColorHigh": "#000000",
        },
    },
},
```

In this example, the overall static color is set to green; however, in the data structure, for the very last layer, the static color has been specified as white.

![image.png](uploads/2e0d985708077a52a75bc3b614902171/image.png)

Despite the low, med, high color controls being configured in Storybook as (green, yellow, and red, respectively), the data structure overrides this configuration with (white, blue, and black). It is also possible to go further by configuring individual layer minimum, medium, and maximum colors.

![image.png](uploads/65f46ba0b746f193e0c8582b907ad327/image.png)

**Notes:**

* Data structure color configuration is optional.
* Data structure color configuration takes precedence over Storybook configuration.