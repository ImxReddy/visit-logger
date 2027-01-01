# Visit Logger

A field-service visit logger for lake and wetland properties — log visits, treatments, and site conditions.

## The problem

Field technicians who manage lakes and wetlands visit the same properties again and again. Each visit has details worth remembering: what was treated, how much product was applied, what the water and site conditions looked like, and when the next visit is due. When those details live in scattered notes and memory, it's easy to lose track of what a property needs.

Visit Logger is being built to keep that history in one place, organized by property.

## Planned features

- **Visit form** — log a property visit with the date, water or site conditions, vegetation seen or treated, notes, and next visit due. *(Planned — not built yet.)*
- **Multiple chemicals per visit** — a visit usually involves several chemicals, so each one is tracked separately with its own amount and unit (ounces or pounds). *(Planned — not built yet.)*
- **Typical nuisance vegetation per property** — each property record will list the nuisance vegetation typically seen there, so a technician knows what to expect before arriving. What was actually seen or treated on a given day belongs to that visit's record. *(Planned — not built yet.)*
- **Visit history by property** — see past visits for a property in one list.
- **Next-visit tracking** — see which properties are due for another visit.

## Data model (designed, not yet implemented)

**Property**
- Property name
- Typical nuisance vegetation for the property
- Notes about the site

**Visit**
- Date of visit
- Chemicals used (one or more, see below)
- Water or site conditions
- Vegetation actually seen/treated
- Notes
- Next visit due

**Chemical application** (a visit has one or more of these)
- Chemical/product name
- Amount used
- Unit: ounces or pounds

## Status

Early stage. The data model is designed and the development setup is done; the visit form is the next thing to build. Features above are described as planned until they actually exist.

## First-commit checklist

- [x] Create the repository with this README
- [ ] Build the visit form (HTML)
- [ ] Save visits and show them in a list
- [ ] Add property records with typical nuisance vegetation
- [ ] Style the page with CSS
- [ ] Add a database and login
- [ ] Deploy a live version and link it here

## Why I'm building this

I'm a field technician moving toward tech work, aiming at AI automation and internal-tools roles while building junior-developer fundamentals. This project turns a real workflow I know from the field into a tool I can explain, debug, and show.
