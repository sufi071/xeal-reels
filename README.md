# XEAL reels
Temporary public hosting for finished reels so Metricool can fetch them. Files are deleted after scheduling.

## Video tools for Claude Code

Opening this repo in Claude Code loads three video plugins from `.claude/settings.json`:

- **anidoodle** (alexgreensh/anidoodle): code-drawn stills, loops and films in 32 styles
- **brag** (latent-spaces/brag): `/brag` makes a short launch video. Needs Node.js 22+ and FFmpeg
- **lemo-opuscar** (lemomo-ai/lemo-opuscar): 99 film styles. Needs Node 20+, FFmpeg 7+, Python 3.11+

Two more are installed by command, not stored here:

- **Manim** (3b1b/manim): `pip install -r requirements.txt`. Needs Python and FFmpeg
- **huashu-art-motion** (alchaincyf/huashu-art-motion): `npx skills add alchaincyf/huashu-art-motion` (about 74 MB, so it is not copied into this repo)

## Motion, 3D and design tools

Loaded by Claude Code from `.claude/settings.json`:

- **HyperFrames** (heygen-com/hyperframes): HTML-to-MP4 video skills
- **Taste Skill** (Leonxlnx/taste-skill): design-taste rules for front-end work
- **Hallmark** (Nutlope/hallmark): landing page skill with curated themes

Registered but switched off. Turn one on with `/plugin install <name>@<name>`:

- **Impeccable** (pbakaus/impeccable): design audit commands. It runs its own script at session start, after every file edit and at session end
- **MCP for Blender** (ahujasid/mcp-for-blender): needs Blender and `uv` on the same computer, then `uvx mcp-for-blender install-addon`
- **OpenDesign** (nexu-io/open-design): needs the OpenDesign app running locally

Libraries, installed with `npm install`: **Remotion**, **GSAP**, **Three.js**.

Skills installed by command (too large to copy here):

- **huashu-motion**: `npx skills add alchaincyf/huashu-motion`
- **OneTake**: clone https://github.com/feitangyuan/onetake into `~/.claude/skills/onetake` (about 140 MB)
- **Anything2Explainer**: clone https://github.com/Vincentwei1021/anything2explainer into `~/.claude/skills/anything2explainer`. Needs Node 18+, FFmpeg and `pip install 'edge-tts==7.2.8' numpy pillow scipy`

Desktop apps, installed on a computer and not through this repo:

- **EffectCraft**: https://github.com/effectcraft-app/effectcraft
- **OpenScreen**: https://github.com/getopenscreen/openscreen
- **ComfyUI**: https://github.com/Comfy-Org/ComfyUI
