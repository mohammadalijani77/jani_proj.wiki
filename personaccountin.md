CREATE PROCEDURE [dbo].[PInsertDaryaft]
	@mablagh int,
	@group1 nvarchar(50),
	@hesab nvarchar(50),
	@shakhs nvarchar(50),
	@data nvarchar(50),
	@description nvarchar(max)

AS
begin 
set nocount on 

insert into tbl_Daryaft values (@mablagh,@group1 ,@hesab,@shakhs,@data,@description)




end