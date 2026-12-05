# Skills Archive (fork of openclaw/skills)

We maintain this fork of [openclaw/skills](https://github.com/openclaw/skills), the archive of all versions of all skills published on ClawHub. Upstream credit: openclaw, the ClawHub skill authors, and contributors. Licence: MIT (see LICENSE in this repository).

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

**Our main site:** https://oviainc.com

**Upstream repository:** https://github.com/openclaw/skills (no longer publicly reachable at the December 5, 2026 check, see the sync section below)

**Upstream project site:** https://clawhub.ai

**Picture note:** this repository holds no image assets of its own at the root, and a picture taken from inside an archived third-party skill would not picture this project, so the header carries no image rather than an unrelated one.

## What this is

An archive, not a product. The upstream project backed up every version of every skill listed on ClawHub, the public skill registry, so that the history of the ecosystem stays inspectable after individual listings change or disappear. Each skill sits under `skills/<author>/<skill-name>/` and typically carries a `SKILL.md` definition with version metadata files beside it. At the fork point the archive holds 13,188 author directories, spanning thousands of skills across automation, data work, development, research, media, and everyday tasks.

The upstream warning stands and we repeat it in full: the archive may contain suspicious or malicious skills. Entries are retained for analysis, and the upstream guidance is to download skills from the ClawHub site rather than from an archive copy, and to treat this repository as a historical record. We endorse that guidance: nothing in this archive should be installed or run without a careful review of the exact version in hand.

Our fork keeps the March 24, 2026 snapshot of that archive unchanged, apart from documentation notes. With the upstream repository no longer publicly reachable, a complete snapshot of the registry at a known date carries reference value of its own: skill formats, version histories, and ecosystem shape can still be studied even where the original listing or repository is gone.

## Story

Upstream opened the project under openclaw on January 6, 2026, as the backup layer behind ClawHub: as the registry grew, every published skill version was mirrored into the repository, producing a running, versioned record of what the agent skill ecosystem actually contained, not a curated selection, but the whole shelf, good and questionable entries alike.

We forked the project into the Oviainc collection on March 24, 2026, at the March 24, 2026 snapshot (tip commit 6e71414, the gws-sheets-append v1.0.1 entry). The fork sits in our collection in the knowledge and research group, and in role the fork is the archive shelf of that group: where the curated skill collections elsewhere in the collection hold sets we evaluate for direct use, this fork holds the unfiltered registry record we evaluate against.

What we evaluate here is the ecosystem in aggregate: how the SKILL.md packaging format is used in the wild across thousands of authors, how skills are versioned and revised over time, which task categories attract the most skills and the most versions, and what a supply chain review has to catch before any archived skill could be trusted, given the upstream warning about suspicious entries. The breadth is the point and the risk at once: the archive is a research corpus for skill design and review practice, never a source of ready to run components.

Where the project fits our work:

- **AI agents:** skills are the unit of reusable agent capability; a full registry archive shows how that unit is packaged, described, and versioned at ecosystem scale, beside the curated skill sets held elsewhere in the collection.
- **Context engineering:** a SKILL.md file is packaged context: instructions, scope, and resources bound into a folder an agent loads on demand. Thousands of real examples make the archive a reference for what clear, loadable context looks like, and for what unclear context looks like.
- **Business intelligence and data:** the archive is a dataset in its own right: category growth, author concentration, and version churn across a public registry are measurable signals about where agent tooling effort is going.
- **Virtual production:** media and creative skills form one slice of the archive, useful as a survey of how production tasks were being packaged for agents at the snapshot date.

## En français

Nous maintenons ce dépôt dérivé de [openclaw/skills](https://github.com/openclaw/skills), l'archive de toutes les versions de toutes les compétences publiées sur ClawHub. Crédit en amont : openclaw, les auteurs des compétences ClawHub et les contributeurs. Licence : MIT (voir LICENSE dans ce dépôt).

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

Archive, et non produit. Le projet en amont sauvegardait chaque version de chaque compétence inscrite sur ClawHub, le registre public de compétences, afin que l'historique de l'écosystème reste consultable. L'avertissement en amont demeure : l'archive peut contenir des compétences suspectes ou malveillantes, et rien dans cette archive ne doit être installé ou exécuté sans un examen attentif de la version exacte en main. Avec le dépôt en amont qui n'est plus accessible publiquement, ce dépôt dérivé conserve l'instantané du 24 mars 2026 et peut en être la copie survivante. Verdict : conserver comme référence.

## En español

Mantenemos esta bifurcación de [openclaw/skills](https://github.com/openclaw/skills), el archivo de todas las versiones de todas las habilidades publicadas en ClawHub. Crédito original: openclaw, los autores de las habilidades de ClawHub y los colaboradores. Licencia: MIT (ver LICENSE en este repositorio).

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier ámbito: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin.

Un archivo, no un producto. El proyecto original respaldaba cada versión de cada habilidad registrada en ClawHub, el registro público de habilidades, para que el historial del ecosistema siguiera siendo consultable. La advertencia original se mantiene: el archivo puede contener habilidades sospechosas o maliciosas, y nada de este archivo debe instalarse ni ejecutarse sin una revisión cuidadosa de la versión exacta en mano. Con el repositorio original ya no accesible públicamente, esta bifurcación conserva la instantánea del 24 de marzo de 2026 y puede ser la copia sobreviviente. Veredicto: conservar como referencia.

## Modifications by Ovia Inc

Documentation only. Upstream code and content are unchanged from the fork point, except for documentation notes added in 2026: a modification reference on November 4, 2026, an expanded treatment (Ovia section, story, and metadata) on November 18, 2026, and a brand refresh on December 5, 2026 that brought the current OVIA definition sentence, the French and Spanish header editions, and the plain picture note into this README. Where a later commit in this repository says otherwise, that commit governs.

## Sync status

No sync is possible on this pass. The upstream repository returned 404 on the public API at the November 10, 2026 star pass, at the November 17, 2026 collection review, at the November 18, 2026 check, and again at the December 5, 2026 check for this pass, and the cross repository comparison endpoint returns 404 as well, so no ahead or behind count against a live upstream can be produced. This fork carries documentation commits of our own on top of the March 24, 2026 fork point snapshot, whose tip is commit 6e71414. The fork is therefore a fixed historical snapshot: nothing to merge, and nothing lost by holding it as it stands. The upstream README below is the fork point version, preserved as received.

## Related repositories

- [ai-services](https://github.com/Oviainc/ai-services), our flagship site: AI agents, machine learning in production, and AI products for business
- [agency-agents-ovia-inc](https://github.com/Oviainc/agency-agents-ovia-inc), the curated agency roster collection, the evaluated counterpart to this unfiltered archive
- [openwork_ovia_inc](https://github.com/Oviainc/openwork_ovia_inc), the guided work surface of the collection, with its own skills manager for reviewed, installable sets
- [artificial-intelligence](https://github.com/Oviainc/artificial-intelligence), our learning and reference hub, with guides across agents, context engineering, data, and virtual production

## Working with us

Start from our site: https://oviainc.com. The contact route there is the fastest way to reach us.

## Licence

MIT, see LICENSE in this repository. Upstream credit remains with openclaw, the ClawHub skill authors, and the upstream contributors. Individual skills in the archive remain the work of their own authors.

---

# Skills

Skills in this repository are backed up from https://clawdhub.com - check them out there for an easier experience (or have your clawdbot do it!)

Disclaimer: there may be suspicious or malicious skills within this repo. We do retain them for a short time for further analysis, we recommend you only use the site to download skills from, and treat this as a historical archive instead.
