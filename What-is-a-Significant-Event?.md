##What is a Significant Event?

As the world is in a state of constant change, Who's on First (WOF) records are constantly changing. With most record changes, a simple field update and update to the`wof:lastmodified` field is sufficient. However, if a **Significant Event** has taken place, a bit more work needs to be completed. 

You might be asking yourself... what exactly is a **Significant Event**?

**Updates that qualify as a Significant Event:**

- Changes to the `wof:placetype`.
- Changes to the geometry, where more than 50% (area or length) is added or removed.
- Moving a feature's location more than (roughly) ten kilometers or five miles from it's original location.

**Some things that are grey areas:**

- Changing the `wof:parent_id`.
- Disputed areas that are claimed by more than one parent id.
- Geometry changes that are less than 50% (area or length).
- Name changes that change the name, but not the spelling of the name.

If a WOF record is updated due to a **Significant Event**, a new record should be made and the following updates should be made:

#####Existing/Old Record
* Update the `superseded_by` field to include the new record's ID.
* Add/update the `edtf_deprecated` with the date of the new record's creation (format: _YYYY-MM-DD_).

#####New Record
* Update the `supersedes` field to include the old record's ID.

Questions? Drop us an [email](stephen.epps@mapzen.com).