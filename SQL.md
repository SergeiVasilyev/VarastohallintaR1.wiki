# Is possible to rent SQL query in getProducts2() function

SQL query get all products according STORAGE_ID. 

Returns all fields from goods table and creates new is_possible_to_rent field whwere get estimated_date if product is not possible to rent or NULL

~~~~sql
WITH full_list AS (
	SELECT * FROM VARASTO_GOODS where STORAGE_ID = 4 ORDER BY ID
), rental_events AS(
	SELECT * FROM VARASTO_RENTAL_EVENT VRE WHERE ITEM_ID IN (SELECT id FROM full_list) AND VRE.RETURNED_DATE isnull ORDER by item_id
)
SELECT *,
CASE
	WHEN full_list.id IN (SELECT item_id FROM rental_events vre INNER JOIN full_list vg on vg.id = vre.item_id inner join varasto_category vc on vc.ID = VG.CAT_NAME_ID where vc.id != 1)
	then (select estimated_date from rental_events where item_id = full_list.id LIMIT 1)
	WHEN full_list.id in (SELECT item_id FROM rental_events vre INNER JOIN full_list vg on vg.id = vre.item_id INNER JOIN VARASTO_CATEGORY VC on VC.ID = VG.CAT_NAME_ID where VC.ID = 1 and vg.amount = 0 and vg.amount_x_contents = 0 AND VRE.RETURNED_DATE isnull AND vg.STORAGE_ID = 4 ORDER BY vg.ID)
	THEN (select estimated_date from rental_events where item_id = full_list.id LIMIT 1)
	ELSE NULL
end is_possible_to_rent
FROM full_list ORDER BY id;
~~~~
