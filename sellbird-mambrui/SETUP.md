# Sellbird for HH Villa Malindi: finding businesses that send guests

Who it targets, in Malindi, Watamu, Kilifi, Mombasa and Nairobi: travel agencies, tour
operators, safari companies, event planners, wedding planners, dive centres, kitesurf schools
and yoga retreats. Each could send its clients, guests or students to stay at HH Villa.
What the first email offers: your partner rate sheet and photo pack, sent the same day.

Run these on your own computer. You need Python 3.11 or newer and a Claude Pro or Max plan.

1. Get Sellbird and install it:
   git clone https://github.com/ethanplusai/sellbird.git && cd sellbird
   python3 -m venv .venv && source .venv/bin/activate && pip install -e .
2. Let the free OpenStreetMap search find these kinds of businesses:
   git apply ../osm-travel-and-accommodation.patch
3. Copy sellbird.local.yaml into the sellbird folder. Replace every "YOUR ..." and "EDIT" value
   (your name, business name, sending email, commission rate, postal address).
4. Turn on the free signals, then search:
   sellbird signals --confirm free
   sellbird discover
   If it says the map servers are busy, wait a few minutes and run it again.
5. Export the list:
   sellbird export --all
6. Before Sellbird sends any email: set up a sending mailbox (Google Workspace on a separate
   domain), add an address-checker key (Reoon has a free tier) to .env, and warm the mailbox
   up for 2-4 weeks. Every email waits for your approval (sellbird dashboard).

OpenStreetMap lists only part of Kenya's travel trade. For a fuller list, Sellbird can use
DataForSEO Business Listings (Google Maps data, about $0.37 per 1,000 businesses, $1 free credit):
   sellbird discover --provider dataforseo_listings --max-spend 1.00
