# Layout system
**Page** 

Our main container, each page start with this. Both Page and Card take in template='pink' or 'white'. Figma reference

**Appbar**

Unless specified otherwise, the default appbar will be applied

**Card**

Use this to divide the page up. 


# Theme
We are currently using both material-ui and styled-components. What have been done so far is:

Using theme provider both from "styled-components" and "material-ui/core/styles". Crafting a working theme
from the customize theme.js. Please use the theme as much as you can. Thanks

**App.tsx**

    import { createMuiTheme, MuiThemeProvider } from "@material-ui/core/styles";
    import {ThemeProvider} from "styled-components";
 
    function App() {
         const customTheme = createMuiTheme(theme)
         return (
             ...
             <MuiThemeProvider theme={customeTheme}>
             <ThemeProvider theme={customeTheme}>
                  ... the App here ...
             </ThemeProvider>
             </MuiThemeProvider>
         )
    }

# Typography

When using Figma, you can tell which font they are using by click on the text

![image](https://user-images.githubusercontent.com/3273671/77654741-bd87c280-6f71-11ea-815b-761621ed60d9.png)

**Text Style: H2 / Left-Aligned / Purple**

-> h2 -> this translate into our theme as
    
    import {Typography} from '@material-ui/core'
    ...
    <Typography variant="h2">
        Profile
     </Typography>

    


