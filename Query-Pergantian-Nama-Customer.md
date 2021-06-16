begin tran
update master_customer set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Special_Price set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Sales_Order set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Sales_Return set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Payment set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Sample_Sponsor set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Order_Entry_Creation set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Order_Entry_Preparation set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
update Order_Entry_Confirmation set customer_name='AWI (KOWI SE)' where Customer_Name='AWI'
rollback
