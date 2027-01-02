# Visit Logger

A field-service visit logger for lake and wetland properties — log visits, per-lake treatments, and site conditions.

## The problem

Field technicians who manage lakes and wetlands visit the same properties again and again. A single property visit can involve treating many lakes, and each visit has details worth remembering: what was treated at each lake, how much product was used across the visit, what the water and site conditions looked like, and when the next visit is due. When those details live in scattered notes and memory, it's easy to lose track of what a property needs.

Visit Logger is being built to keep that history in one place, organized by property.

## Planned features

- **Visit form** — log a property visit with the date, wind speed, technician, conditions/notes, and next visit due. *(Property and Visit sections built in HTML; lake rows and chemical rows are next.)*
- **Per-lake tracking** — some properties involve treating up to 25 lakes in one visit, so each lake gets its own row: lake name/number, treatment toggles (Algae, Submersed Weeds, Grasses & Brush, Floating Weeds, Bacteria, Pond Dye, Trash Pickup, Inspection, Erosion), and water level (Low / Normal / High). *(Planned — not built yet.)*
- **Chemical usage per visit** — a visit usually involves several chemicals, so each one is tracked separately with its own amount and unit (ounces or pounds). These are totals for the whole visit, not per lake, and the section is internal-only — not shown to customers. *(Planned — not built yet.)*
- **Typical nuisance vegetation per property** — each property record will list the nuisance vegetation typically seen there, so a technician knows what to expect before arriving. What was actually treated on a given day belongs to that visit's per-lake rows. *(Planned — not built yet.)*
- **Visit history by property** — see past visits for a property in one list.
- **Next-visit tracking** — see which properties are due for another visit.

## Data model (designed, not yet implemented)

**Property**
- Property name
- Typical nuisance vegetation for the property
- Notes about the site

**Visit**
- Date of visit
- Wind speed
- Technician
- Conditions / notes
- Next visit due
- Up to 25 lakes treated in one visit (see below)
- Chemical usage for the visit (see below)

**Lake** (a visit has one row per lake treated, up to 25)
- Lake name / number
- Treatments applied: Algae, Submersed Weeds, Grasses & Brush, Floating Weeds, Bacteria, Pond Dye, Trash Pickup, Inspection, Erosion
- Water level: Low, Normal, or High

**Chemical application** (a visit has one or more of these; totals for the whole visit, internal-only)
- Chemical/product name
- Amount used
- Unit: ounces or pounds

## Design notes

The model was refined through corrections from real field workflow:

- Typical nuisance vegetation belongs on the Property record, because it's usually true visit after visit; what happened on one day belongs on the Visit.
- A visit uses multiple chemicals, each tracked separately with its amount in ounces or pounds.
- Some properties mean treating up to 25 lakes in one visit, so treatments are tracked per lake, not just per visit.
- Chemical usage is tracked as per-visit totals (internal-only), and water level is exactly Low, Normal, or High.

## Status

Early stage. The data model is designed, the development setup is done, and the Property and Visit sections of the form are built in HTML and committed locally (first commit, January 2027). Next: the first lake card, chemical rows, styling, and connecting the local repository to GitHub so the code lands here. Features above are described as planned until they actually exist in this repository.

## First-commit checklist

- [x] Create the repository with this README
- [x] Build the visit form's Property and Visit sections (HTML)
- [ ] Add the first lake card (name/number, treatment toggles, water level)
- [ ] Add chemical usage rows (per-visit totals, internal-only)
- [ ] Connect the local repository and push the code to GitHub
- [ ] Save visits and show them in a list
- [ ] Add property records with typical nuisance vegetation
- [ ] Style the page with CSS
- [ ] Add a database and login
- [ ] Deploy a live version and link it here

## Why I'm building this

I'm a field technician moving toward tech work, aiming at AI automation and internal-tools roles while building junior-developer fundamentals. This project turns a real workflow I know from the field into a tool I can explain, debug, and show.
