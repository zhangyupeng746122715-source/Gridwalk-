# GridWalk — setup and tracking

*Renamed to GridWalk: grid for the network, walk for the surveyor walking the line pole by pole.*

Two pages, one folder:

- **index.html** — the field app, installed on the 8 surveyor phones.
- **tracker.html** — the supervisor console, opened on your computer.

---

## 1. Put the folder online (once, about five minutes)

The app has to be served from a web address so it can install on the phones
and then run with no network.

**GitHub Pages**

1. Create a free account on `github.com`.
2. Top right, **+**, then **New repository**. Name it `gridwalk`,
   tick **Public**, then **Create repository**.
3. On the empty repository page click **uploading an existing file**.
   Drag in the unzipped files, all of them, including the hidden `.nojekyll`.
   Then **Commit changes**.
4. **Settings** tab, **Pages** in the left menu. Under Build and deployment set
   Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, Save.
5. Wait a minute and refresh. The address appears at the top of that page:
   `https://YOURNAME.github.io/gridwalk/`

The field app is that address. The tracker is the same address followed by
`tracker.html`.

The repository has to be Public for free Pages. Only the app is published
there, never any survey data, which stays on the phones and on your computer.

**Updating later.** Phones keep the app in a cache. After replacing any file,
open `sw.js` and change the first line, for example `v4` to `v5`. Without that
the phones keep running the old version.

---

## 2. Install on the 8 phones

On each phone, with network:

1. Open the link in **Chrome**.
2. Menu, then **Install app** (or "Add to Home screen").
3. The GridWalk icon appears on the home screen.
4. Open it once with network, after that it works **offline**.
5. Allow **location** when Chrome asks.

On iPhone: Safari, Share button, "Add to Home Screen".

On first launch the surveyor picks a code **SURV-01 to SURV-08** and types
their name. Asked once only. Give a different code to each of your eight
surveyors, that is what makes the tracking work.

---

## 3. A surveyor's day

1. Fill in the transformer zone at the top of the **Capture** tab.
2. Record the **poles** in order, from the transformer towards the end.
3. Record the **spans** between poles, the length is computed automatically.
4. Record the **customers**, picking the pole from the drop down list.
5. Open **Checks** and fix everything shown in red.
6. Open **Send**, tap "Create my send file", share it by WhatsApp or e-mail.

Records stay on the phone until someone taps Erase. Surveyors erase only
after you confirm you have their file.

---

## 4. Your tracking

Open **tracker.html** on the computer and drop the files you received into it.

- **Team tracking** — who has sent, how many points, date of the last record,
  who is behind, number of issues per surveyor.
- **Transformer summary** — the quantity take-off, all surveyors combined.
- **Issues** — including conflicts between surveyors, such as the same pole
  number captured twice, a duplicated meter, or two poles recorded less than
  3 m apart.
- **Merge and export** — one CSV per sheet, whole team combined, same headers
  as your Excel workbook plus an Agent column.

Nothing goes to the internet. Everything stays on the phones and on your
computer.

---

## Numbering

Numbers are prefixed with the surveyor code, for example `P01001` for SURV-01
and `P02001` for SURV-02, so two surveyors cannot create the same pole number.
If your drawings need one continuous series instead, say so and I will switch
to fixed ranges per surveyor.

## Coordinates

GPS is converted automatically into the REG grid: Transverse Mercator, central
meridian 30 degrees, scale factor 0.9999, false easting 500 000, false northing
5 000 000. The X and Y columns come out ready to use.

---

## Utility Network alignment

REG collects in ArcGIS Field Maps against the Utility Network model, with the
layers Structure Junction, Electric Line, Electric Device and Electric Junction.
Every record in this app now also carries the Field Maps attributes, shown in
the **Utility Network** card under the main form:

| App record | Field Maps layer | Asset group |
|---|---|---|
| Pole | Structure Junction | LV Pole |
| Span, derived from the poles | Electric Line | Low Voltage Overhead Conductor |
| Transformer | Electric Device | Distribution Transformer |
| Customer | Electric Junction | to be confirmed with REG GIS |

Grey boxes fill themselves:

- **Height** from `Height_m`
- **Mechanical Strength (dAN)** from `Wooden_Pol`, so S140 becomes 140
- **Conductor size(mm2)**, **Phases** and **Rated Current (A)** from `Conductor`,
  the current coming from REG table 10
- **Service Pole** turns to Yes as soon as a customer is attached to that pole
- **Supported subnetwork name** and **Subnetwork controller name** from `TRF_Name`

The Send tab produces a CSV per Field Maps layer alongside the workbook CSVs.

---

## Administrative location and time

District, Sector, Cell and Village are typed once per transformer zone, at the
top of the Capture tab, and are then stamped onto every pole, span, customer and
transformer without any extra typing. On the Customer form the four fields are
also shown and can be edited, because a village boundary sometimes runs through
a transformer zone.

Every record also carries the exact moment it was taken. It appears on each card
in the List tab and comes out as two separate columns, `Date` and `Time`, in
every export. Times are the phone's local time, not UTC, so they match what the
surveyor saw on screen.

The tracker adds a Villages column per surveyor and shows the date and time of
each surveyor's last recorded point, which makes an idle phone obvious.

---

## Spans are no longer recorded, they are derived

There is no separate span record. On the pole form the surveyor picks
**From_Pole**, the pole the conductor was strung from, and the **Conductor**.
The box defaults to the pole just recorded, so walking a line in order means
one tap per pole. The span, its length and its geometry then come from the two
sets of coordinates.

At a tee-off the surveyor picks the parent pole instead of accepting the
default, which is what keeps branches correct.

The LV Lines sheet and the Electric Line layer are still exported, built from
that chain, with the from and to coordinates included.

---

## On-site helpers for the surveyor

**Repeat mode.** A tick box at the top of the attribute form keeps the values
that usually stay the same from one point to the next: for a pole that is
Structure, Height, class, Assembly, Conductor and TRF_Name; for a customer it
is cable, customer type, meter type and the four location fields. A line above
the form shows what was carried over, so the surveyor only changes what differs.
Untick it to start clean.

**Mini-map.** A small offline map on the Capture tab shows every point already
taken, the pole chain as a blue line, the current GPS position as a yellow dot,
and a scale bar. No network or tiles needed, it is drawn from the coordinates,
so it works in weak-signal areas. It answers the two field questions at a
glance: have I already done this pole, and am I still on the line.

**Progress line.** Under the header: poles, spans, customers and metres walked,
updated on every save, with a tick confirming each record is stored on the phone.

---

## Customer location

The surveyor now stands at the customer meter and records the point there, so
the customer's own GPS position is captured, not just the pole's.

- Leave **Horizontal distance** blank and the app measures it from the supply
  pole to where you stand, straight from GPS. Type a tape figure only when you
  want to override it.
- **Distance source** shows whether the length came from GPS or a tape.
- The export now has clearly named columns: **Pole_X / Pole_Y** for the supply
  pole and **House_X / House_Y** for the customer, instead of two unlabelled
  X/Y pairs.
- On the mini-map each customer is joined to its pole by a thin line, so the
  service drops are visible and a wrong pole link stands out.

---

## Full workbook alignment

The three sheets now carry every column of your workbook, in the same order.

**Customer**: POLES, X, Y (the supply pole), HSE No., Horizontal distance, REAL
LENGTH OF SERVICE CABLE, FIRST NAME, Second Name, TYPE OF CUSTOMMER, X, Y (the
house), READYBOARD, Meter_number, ID, UPI, Phone_number, Meter Type, then
Service_Cable and Distance source, then the location and audit columns.

**Pole**: TRF_Name, Structure, Height_m, Pole_Numbe, X, Y, Wooden_Pol,
STAY_ASSEM, Flaying_st, Earthing, Assembly, plus From_Pole, Conductor and the
computed span length, then location and audit columns. Substation, Feeder_Nam
and Earth_Ohm were removed at your request.

**Transformer surveying summary** now matches your sheet line for line:
Length of cable with each service cable size and Total Service Cable, the LV
line conductors labelled like "3x35+54.6mm2 - 35 mm2 3phase ABC" with Total
Length of LV Lines, poles by class, Infrastructures by customer type with TOTAL
Customers, all nine Assemblies, then Earthing, overhead stay, Stay, single
Phase, Three Phase and ReadyBord.

The summary is now visible on the phone in a new **Summary** tab, and on the
tracker it can be downloaded as a CSV with the **Download this summary as CSV**
button.

---

## Data safety fix

Earlier builds could lose points on some phones: once photos filled the small
localStorage space, a save would fail silently and the file appeared saved when
it was not. This is fixed.

- Records are now stored in **IndexedDB**, which is large enough for photos, with
  localStorage kept only as a fast mirror.
- **Every save is verified.** If the write did not land, a red banner appears and
  the save bar shows "NOT saved - send your file now", instead of losing work
  quietly. The points stay in memory so they can be exported straight away.
- Restore never overwrites good data with an empty list.

If a surveyor ever sees the red banner, they open the Send tab, create the file,
and send it immediately; then free some phone storage or reinstall the app.

---

## Simplified field build (v10)

The app is now focused on fast, complete field capture, not compliance.

- **REG compliance checks removed.** No more red warnings on the standard. The
  app captures and computes; it does not judge.
- **Distances tab** replaces Checks. It shows kilometres walked along the line,
  LV line length by conductor, and service cable by size, all from GPS. The tab
  badge shows km walked, and the header line shows it too.
- **No empty cells on export.** Every column a formula can fill is resolved at
  save time: span length, service cable real length, X and Y, District to
  Village, date and time. The file opens in Excel ready to use; only identity
  fields like meter number and ID are left for the office.
- **Excel-clean CSV.** Each file starts with a BOM and a "sep=," line, so Excel
  splits the columns correctly on any computer, French locale included.
- **Offline.** Once opened once with network, the app runs with no internet.
  Records are stored in IndexedDB on the phone. Only creating the send file and
  updating the app need a connection.
