CREATE PROCEDURE [dbo].[PUpdaeAshkhas]
	@Id int,
	@name nvarchar(50),
	@description nvarchar(max),
	@flig tinyint,
	@data nvarchar(50) 
AS
	begin 


	update tbl_Ashkhas set name=@name ,description=@description,flig=@flig,data=@data
	where Id=@Id


	end