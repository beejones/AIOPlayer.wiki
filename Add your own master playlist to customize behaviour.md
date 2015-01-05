This is an example of a master.asx playlist.  

`
<ASX version = "3.0">      
   <ABSTRACT>All in one player master playlist</ABSTRACT>     

   <TITLE>All in one player master playlist</TITLE>      

   <AUTHOR>beejones</AUTHOR>      

   <ENTRY>      

      <TITLE>default</TITLE>     

      <REF HREF = ".\SamplePlaylists\default.asx"/>      

   </ENTRY>     

   <ENTRY>   

      <TITLE>channels</TITLE>   

      <REF HREF = ".\SamplePlaylists\tv.asx" />   

   </ENTRY>   

   <ENTRY>    

      <TITLE>homecontrol</TITLE>    

      <REF HREF =  ".\SamplePlaylists\homecontrol.asx" />      

   </ENTRY>     

</ASX>     

`        

The settings file needs to point to this master playlist via the setting:    

`
<Setting Name="MasterPlaylist" Type="System.String" Scope="User">    
  <Value Profile="(Default)">.\SamplePlaylists\master.asx</Value>     
</Setting>     
`   

The TITLE keywords are also defined in the settings file as follows:     

`
   <Setting Name="NameDefaultPlaylist" Type="System.String" Scope="User">    
       <Value Profile="(Default)">default</Value>     
   </Setting>    
   <Setting Name="NameChannelPlaylist" Type="System.String" Scope="User">      
       <Value Profile="(Default)">channels</Value>     
   </Setting>     
   <Setting Name="NameHomeControlPlaylist" Type="System.String" Scope="User">    
       <Value Profile="(Default)">homecontrol</Value>     
   </Setting>     
`    

You can setup you own behaviour by specifying your own playlists in master.asx.     


default.asx defines the channel that starts playing/streaming when the AOIPlayer starts. This is ideal to show e.g. camera output.    
channels.asx defines the buttons (image & reference) for your own channels.     
homecontrol.asx defines the buttons (image & reference) for you own browser elements.     


