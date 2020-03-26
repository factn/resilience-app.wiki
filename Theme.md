# Theme
We are currently using both material-ui and styled-components. What have been done so far is:

Using theme provider both from "styled-components" and "material-ui/core/styles". Crafting a working theme
from the customize theme.js. Please use the theme as much as you can. Thanks

How it work is in App.tsx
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