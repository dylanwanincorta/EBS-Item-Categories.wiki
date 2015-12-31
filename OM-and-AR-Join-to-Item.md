Here is a link to a discussion about this topic.

[relation between ra customer trx lines all with mtl system items b](http://oracle.ittoolbox.com/groups/technical-functional/oracle-apps-l/relation-between-ra_customer_trx_lines_all-with-mtl_system_items_b-1876926)

I think that the solution of using INTERFACE_LINE_ATTRIBUTE10 may not be correct.

According to [this documentation](https://docs.oracle.com/cd/E26401_01/doc.122/e49059/T393393T486766.htm), the INTERFACE_LINE_ATTRIBUTE10 stores OE_ORDER_LINES.SHIP_FROM_ORD_ID.  It is a typo as [according to eTRM](http://etrm.oracle.com/pls/etrm/etrm_pnav.show_object?c_name=OE_ORDER_LINES_ALL&c_owner=ONT&c_type=TABLE), the table column should be SHIP_FROM_ORG_ID.

However, not all invoice lines come from Order Management.  For the invoice lines that are not coming from Order Management, the item is validated against the Item Validation Organization.  THis is described in both [R11](https://docs.oracle.com/cd/A60725_05/html/comnls/us/ar/setup02.htm) and [R12 documentations](https://docs.oracle.com/cd/E18727_01/doc.121/e13510/T447343T355914.htm#I_stpsysops).


