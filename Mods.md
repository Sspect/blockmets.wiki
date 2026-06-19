
<table>
  <thead>
    <tr>
      <th>Image</th>
      <th>Name</th>
      <th>Link</th>
      <th>Description</th>
      <th>Server/client</th>
      <th>Dependencies</th>
      <th>Used version</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img alt="Yet Another World Protector icon" src="https://github.com/user-attachments/assets/00dd41b2-a6d0-47e3-b112-202212c95cd7" /></td>
      <td>Yet Another World Protector</td>
      <td><a href="https://modrinth.com/mod/yawp/versions">Modrinth</a></td>
      <td>A protection and administration mod, commonly called YAWP. It can protect areas and creations from actions performed by players, mobs, and the environment.</td>
      <td>Server</td>
      <td><a href="https://modrinth.com/mod/forge-config-api-port">Forge Config API Port</a> on Fabric</td>
      <td>To be confirmed</td>
    </tr>
    <tr>
      <td><img alt="Forge Config API Port icon" src="https://github.com/user-attachments/assets/f7dcb0ad-187f-447d-8921-8a57c3de866e" /></td>
      <td>Forge Config API Port</td>
      <td><a href="https://modrinth.com/mod/forge-config-api-port">Modrinth</a></td>
      <td>A library that makes the Forge and NeoForge configuration systems available to mods on Fabric and other mod loaders. It is required by the Fabric version of YAWP.</td>
      <td>Server and client</td>
      <td>Fabric API may be required by mods using the library</td>
      <td>26.2 Fabric — exact mod version to be recorded</td>
    </tr>
    <tr>
      <td><img alt="Fabric API icon" src="REPLACE_WITH_RESIZED_IMAGE_URL" /></td>
      <td>Fabric API</td>
      <td><a href="https://modrinth.com/mod/fabric-api">Modrinth</a></td>
      <td>The standard collection of hooks and compatibility APIs used by many Fabric mods. I keep it installed because several mods depend on functionality provided by it.</td>
      <td>Server and client</td>
      <td>Fabric Loader</td>
      <td>26.2 Fabric — exact API version to be recorded</td>
    </tr>
  </tbody>
</table>

bluemap port

config/bluemap/webserver.conf
```
25665
```
voic chat port

config/voicechat/voicechat-server.properties
```
25675
```