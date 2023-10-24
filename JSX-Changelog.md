import React from "react"
import { Markdown, PromoBanner, Anchor } from "@mmrl/ui"

function Changelog() {
  return (
    <>
      <PromoBanner sx={{ mb: 5.625 }}>The only high customizable root module manager. Always check our <Anchor color="#fae" href="https://github.com/DerGoogler/MMRL/releases">releases</Anchor>. Install <Anchor color="#fae" module="mmrl_install_tools" href="https://github.com/Googlers-Repo/mmrl_install_tools">MMRL Install Tools</Anchor> to grain access to the explore install</PromoBanner>
      <Markdown fetch="https://raw.githubusercontent.com/wiki/DerGoogler/MMRL/Changelog.md" />
    </>
  );
}

export default Changelog;
