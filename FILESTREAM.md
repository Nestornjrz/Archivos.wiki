El FILESTREAM  en SqlServer no viene activado de entrada, hay que activarlo, un sitio que me ayudo mucho para activarlo es este: http://www.guillesql.es/Articulos/Configurar_Almacenamiento_FILESTREAM_SQLServer.aspx 

Para los primeros commits utilizo una tabla para ir probando el FilesTream y las demás cosas que necesito para guardarlo y recuperarlo, la tabla es la siguiente:

    CREATE TABLE [dbo].[Documentos](
          Id uniqueidentifier ROWGUIDCOL NOT NULL UNIQUE,
          Nombre nvarchar(255) NOT NULL,
          DocumentoFile varbinary(max) FILESTREAM NULL
    )

Esto lo quite de: http://www.programmingapps.net/2014/12/sql-server-guardar-ficheros-usando-filestream/ 