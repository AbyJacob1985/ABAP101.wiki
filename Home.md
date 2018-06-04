*****READ_TEXT  function module



DATA: BEGIN OF lt_ttab OCCURS 0.
        INCLUDE STRUCTURE tline.
DATA: END OF lt_ttab.

DATA: lv_name LIKE thead-tdname.

CONCATENATE sy-mandt  '00000'  '9001646' INTO lv_name.

PERFORM read_text TABLES lt_ttab
                  USING  'KOPF'
                         'AUFK'
                         lv_name.

BREAK-POINT.

LOOP AT lt_ttab.
  WRITE:/ lt_ttab.
ENDLOOP.

************************************************************************
* READ_TEXT.
************************************************************************
FORM read_text TABLES lt_tab
               USING  id
                      object
                      name.

  DATA: BEGIN OF header.
          INCLUDE STRUCTURE thead.
  DATA: END OF header.

  CLEAR lt_tab.
  REFRESH lt_tab.

  CALL FUNCTION 'READ_TEXT'
    EXPORTING
      client                  = sy-mandt
      id                      = id                          ""KOPF
      language                = sy-langu
      name                    = name                        "" 9001646
      object                  = object                      ""AUFK
    IMPORTING
      header                  = header
    TABLES
      lines                   = lt_tab
    EXCEPTIONS
      id                      = 1
      language                = 2
      name                    = 3
      not_found               = 4
      object                  = 5
      reference_check         = 6
      wrong_access_to_archive = 7
      OTHERS                  = 8.


ENDFORM.                    "read_text
