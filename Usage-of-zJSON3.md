# Create a JSON string 

Creating a JSON document with ABAP data (you can pass any structure/table/complex data, except objects)

```
SELECT carrid AS carrier, carrname AS name
   FROM scarr
   INTO TABLE @DATA(scarr_t)
   UP TO 3 ROWS.

DATA(json_doc) = zcl_json_document_3=>create_with_data( scarr_t ).
cl_demo_output=>display_json( json_doc->get_json( ) ).
```

Result

```
{
 "itab":
 [
  {
   "carrier":"AA",
   "name":"American Airlines"
  },
  {
   "carrier":"AB",
   "name":"Air Berlin"
  },
  {
   "carrier":"AC",
   "name":"Air Canada"
  }
 ]
}
```

# Multiple data objects

```
SELECT carrid AS carrier, carrname AS name
   FROM scarr
   INTO TABLE @DATA(scarr_t)
   UP TO 3 ROWS.

SELECT planetype, seatsmax
  FROM saplane
  INTO TABLE @DATA(planes)
  UP TO 3 ROWS.

DATA(json_doc) = zcl_json_document_3=>create( ).
json_doc->append_data( data = scarr_t iv_name = 'carrier' ).
json_doc->append_data( data = planes iv_name = 'planes' ).

cl_demo_output=>display_json( json_doc->get_json( ) ).
```

Result

```
{
 "carrier":
 [
  {
   "carrier":"AA",
   "name":"American Airlines"
  },
  {
   "carrier":"AB",
   "name":"Air Berlin"
  },
  {
   "carrier":"AC",
   "name":"Air Canada"
  }
 ],
 "planes":
 [
  {
   "planetype":"146‑200",
   "seatsmax":112
  },
  {
   "planetype":"146‑300",
   "seatsmax":128
  },
  {
   "planetype":"727‑200",
   "seatsmax":189
  }
 ]
}
```
