import React from "react" 
import { Markdown, Anchor } from "@mmrl/ui" 
import { Paper, Box, Typography } from "@mui/material" 
import { CodeOutlined } from "@mui/icons-material" 
import { useTheme } from "@mmrl/hooks" 
 
function PromoBanner() { 
  const { theme } = useTheme() 
 
  return ( 
    <Paper 
      elevation={0} 
      sx={{ 
        mb: 5.625, 
        color: theme.palette.text.primary, 
        borderRadius: "12px", 
        transition: "border 150ms cubic-bezier(0.4, 0, 0.2, 1) 0ms, box-shadow 150ms cubic-bezier(0.4, 0, 0.2, 1) 0ms", 
        overflow: "hidden", 
        display: "flex", 
        flexDirection: "column", 
        padding: "24px", 
        background: 
          `linear-gradient(333deg, ${theme.palette.background.default} 0%, ${theme.palette.background.paper} 83%) padding-box, 
           linear-gradient(22deg, rgba(188,2,194,1) 0%, rgba(74,20,140,1) 100%) border-box`, 
        border: "1px solid transparent", 
      }} 
    > 
      <Box 
        sx={{ 
          marginTop: "auto", 
          marginBottom: "auto", 
        }} 
      > 
        <Box 
          sx={{ 
            display: "flex", 
            justifyContent: "left", 
            alignSelf: "center", 
            alignItems: "center", 
          }} 
        > 
          <CodeOutlined 
            sx={{ 
              display: "flex", 
              mr: 0.5, 
              WebkitUserSelect: "none", 
              MozUserSelect: "none", 
              MsUserSelect: "none", 
              userSelect: "none", 
              width: "1em", 
              height: "1em", 
              fill: "#fff", 
              WebkitFlexShrink: "0", 
              MsFlexNegative: "0", 
              flexShrink: "0", 
              WebkitTransition: "fill 200ms cubic-bezier(0.4, 0, 0.2, 1) 0ms", 
              transition: "fill 200ms cubic-bezier(0.4, 0, 0.2, 1) 0ms", 
              fontSize: "1.5rem", 
            }} 
          /> 
          <Typography 
            sx={{ 
              color: "#fff", 
              display: "flex", 
              justifyContent: "left", 
              alignContent: "center", 
              alignSelf: "center", 
              mr: 2, 
              fontFamily: "monospace", 
              fontWeight: 700, 
              letterSpacing: ".3rem", 
              textDecoration: "none", 
            }} 
          > 
            Magisk Module Repo Loader 
          </Typography> 
        </Box> 
 
        <Typography 
          sx={{ 
            color: "#fff", 
          }} 
          variant="body1" 
        > 
          The only high customizable root module manager. Always check our <Anchor href="https://github.com/DerGoogler/MMRL/releases">releases</Anchor>. Install <Anchor module="mmrl_install_tools" href="https://github.com/Googlers-Repo/mmrl_install_tools">MMRL Install Tools</Anchor> to grain access to the explore install 
        </Typography> 
      </Box> 
    </Paper> 
  ) 
} 
 
 
function Changelog() { 
  const { theme } = useTheme() 
 
  return ( 
    <Box sx={{ 
      "& code, pre": { 
         background: 
          `linear-gradient(${theme.palette.background.paper} 0 0) padding-box, 
           linear-gradient(268deg, rgba(188,2,194,1) 0%, rgba(74,20,140,1) 100%) border-box`, 
        border: "1px solid transparent", 
      } 
    }}> 
      <PromoBanner /> 
      <Markdown fetch="https://raw.githubusercontent.com/wiki/DerGoogler/MMRL/Changelog.md" /> 
    </Box> 
  ); 
} 
 
export default Changelog;