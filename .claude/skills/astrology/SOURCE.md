Source: https://github.com/aryaminus/astro (MIT, see LICENSE)
Commit: 82df4c1c285cb470625373a716bab86c343e4b6e

Local changes: left out the REST and MCP server scripts and the build script;
removed the remote-server fallback and the blanket `python3` permission from SKILL.md.

Engine fixes: corrected the Navamsa (D9) starting signs for earth and water signs,
and its ascendant, which used the Sun. Disabled the other divisional charts, which
reused the D9 rule for every division.
