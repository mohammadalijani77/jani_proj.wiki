CREATE PROCEDURE [dbo].[PDeletAshkhas]
	@Id int 


	as 
begin 
set nocount on 



delete from tbl_Ashkhas where Id=@Id

end