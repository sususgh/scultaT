# DSH BigFish integration

This repository can be used as the standalone geometry backend for the user's BigFish Skill:

- BigFish Skill: https://github.com/sususgh/bigfish-sculta-skill
- BigFish integration guide: https://github.com/sususgh/bigfish-sculta-skill/blob/main/sculta_fallback/README.md

## Role in the DSH pipeline

BigFish interprets the natural-language design request and authors Sculta-Pipe. Sculta executes the geometry, checks strict mesh invariants, renders previews, and exports model files. This is a geometry engine, not a language model or a text/image-to-3D neural model.

## Run without Blender

The zero-install npm/WASM route uses Node.js 18+:

\`\`\`powershell
npx -y -p sculta-3d sculta-mcp
\`\`\`

Register that command as a separate stdio MCP server named \`sculta\` in the DSH MCP host. The server exposes \`eval\`, \`inspect\`, \`tx\`, and \`export\`.

To build this repository's own source instead of using the npm package:

\`\`\`powershell
git clone https://github.com/sususgh/scultaT.git
cd scultaT
cargo build --release
\`\`\`

Register the resulting \`target/release/sculta-mcp.exe\` on Windows (or the platform binary on Linux/macOS) using its absolute path.

## Expected fallback behavior

- If Blender and its DSH bridge are available, BigFish may use Blender for scene editing, organic modeling, and animation.
- If Blender is unavailable or disconnected but this Sculta MCP server is connected, BigFish should generate supported parametric/hard-surface geometry directly and export GLB/STEP/3MF/STL/OBJ plus PNG/SVG previews as requested.
- If neither backend is connected, BigFish must report the missing backend and must not claim that a model was generated.

Sculta does not provide Blender's organic sculpting, texture painting, production character rigging, or complex animation. For those tasks, use Blender or a separately installed specialized model.
