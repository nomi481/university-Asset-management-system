# University Asset Management System (UAMS)

Django app: asset register, departments/locations, assignment history, maintenance,
depreciation, audit verification, QR labels, CSV export, role-based access.

## Run
    python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py seed_demo        # optional demo data
    python manage.py runserver
Open http://127.0.0.1:8000/ (dashboard) and http://127.0.0.1:8000/admin/ (data entry).

## Roles
In /admin/ > Groups create e.g. "Store keeper" (add/change assets, assignments),
"Auditor" (view + change assets), "Department head" (view only). Make users staff and assign a group.

## Typical workflow
1. Add Departments, Locations, Categories, Vendors.
2. Add Assets (tag UNI-00001 is generated automatically).
3. Record Assignments when an asset is issued or moved; log Maintenance when it breaks.
4. Yearly audit: Assets list > select > action "Mark selected assets as verified".
5. Open an asset page to print its QR label; download reports as CSV.
