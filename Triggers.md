### Set return date to date_now value in Rental_event table where product catigory is consumables and return date is past due. 

```SQL
CREATE OR REPLACE function upd_returned_date() returns trigger as $upd_returned_date$
   begin
      UPDATE VARASTO_RENTAL_EVENT set RETURNED_DATE=now()
         FROM VARASTO_GOODS VG
         where VARASTO_RENTAL_EVENT.ITEM_ID = VG.id and RETURNED_DATE isnull and estimated_date<now() and VG.cat_name_id = 1;
   return NULL;
   end;
$upd_returned_date$ LANGUAGE plpgsql;

CREATE OR REPLACE TRIGGER upd_returned_date BEFORE INSERT ON VARASTO_RENTAL_EVENT
   FOR EACH statement EXECUTE PROCEDURE upd_returned_date();
```

### Trigger for tests. Update consumables that are past due.

When we add something to the Rental_event table, the trigger will update all consumables that are past due and set Remarks to 6.

```SQL
CREATE OR REPLACE function upd_returned_date() returns trigger as $upd_returned_date$
   begin
      UPDATE VARASTO_RENTAL_EVENT set REMARKS='6'
         FROM VARASTO_GOODS VG
         where VARASTO_RENTAL_EVENT.ITEM_ID = VG.id and RETURNED_DATE isnull and estimated_date<now() and VG.cat_name_id = 1;
      return NULL;
      end;
$upd_returned_date$ LANGUAGE plpgsql;

CREATE OR REPLACE TRIGGER upd_returned_date BEFORE INSERT ON VARASTO_RENTAL_EVENT
    FOR EACH statement EXECUTE PROCEDURE upd_returned_date();
```