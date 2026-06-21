

# Always Useful Mods

These are the mods I keep around because they solve recurring server problems without forcing players to install anything extra.

<table>
	<tr>
		<th>Image</th>
		<th>Name</th>
		<th>Link</th>
		<th>Dependencies</th>
	</tr>
	<tr>
		<td><img src="https://cdn.modrinth.com/data/py6EMmAJ/872cce425c86cd7e0b96fb7ba092446ca0c74bb0_96.webp" alt="Yet Another World Protector" width="48"></td>
		<td>Yet Another World Protector</td>
		<td><a href="https://z0rdak.github.io/yawp-docs/">Wiki</a></td>
		<td>None listed</td>
	</tr>
	<tr>
		<td colspan="4">I added YAWP for region protection and flag-based build safety. Useful examples include <code>keep-inv</code>, <code>no-pvp</code>, and <code>fire-tick</code>. Full flag list: <a href="https://z0rdak.github.io/yawp-docs/docs/concepts/flags/flag-list">flag list</a>.</td>
	</tr>
	<tr>
		<td><img src="https://cdn.modrinth.com/data/9eGKb6K1/icon.png" alt="Simple Voice Chat" width="48"></td>
		<td>Simple Voice Chat</td>
		<td><a href="https://modrepo.de/minecraft/voicechat/wiki">Wiki</a></td>
		<td>Fabric API on Fabric/Quilt</td>
	</tr>
	<tr>
		<td colspan="4">Server-side proximity voice chat. On Fabric, this is the mod that needs the extra voice-chat setup. The server port is controlled in <code>config/voicechat/voicechat-server.properties</code> and I use <code>25675</code>.</td>
	</tr>
	<tr>
		<td><img src="https://bluemap.bluecolored.de/assets/BluemapBanner.png" alt="BlueMap" width="48"></td>
		<td>BlueMap</td>
		<td><a href="https://bluemap.bluecolored.de/wiki/">Wiki</a></td>
		<td>None listed</td>
	</tr>
	<tr>
		<td colspan="4">BlueMap is the live web map. I keep it around because it makes the world easier to inspect without joining the game. The webserver config lives in <code>config/bluemap/webserver.conf</code> and I use <code>25665</code>. This might need to change if the server is ever hosted somewere else.<br><a href="http://oslo25.spillvert.no:25665/">Mapp as of 2026</a></td>
	</tr>
	<tr>
		<td><img src="https://luckperms.net/img/logo.a4ca2166.svg" alt="LuckPerms" width="48"></td>
		<td>LuckPerms</td>
		<td><a href="https://luckperms.net/wiki">Wiki</a></td>
		<td>None listed</td>
	</tr>
	<tr>
		<td colspan="4">Permissions management for admins and helpers. This is the one I use for groups, ranks, and command access. Common entry points are <code>/lp editor</code>, <code>/lp user</code>, and <code>/lp group</code>.</td>
	</tr>
	<tr>
		<td><img src="https://cdn.modrinth.com/data/LVN9ygNV/919c0c39af397c4e62b6980018e31e9f763bf6d5_96.webp" alt="Ledger" width="48"></td>
		<td>Ledger</td>
		<td><a href="https://quiltservertools.github.io/Ledger/latest/">Wiki</a></td>
		<td>Fabric Language Kotlin</td>
	</tr>
	<tr>
		<td colspan="4">Logging and rollback checks for moderation. I use this when I need to inspect player actions, block placement, or other server events quickly.</td>
	</tr>
	<tr>
		<td><img src="https://cdn.modrinth.com/data/1wndQzER/e7bf5d03d841d537b00a59561c732355e0f7615b.png" alt="Vaulted End" width="48"></td>
		<td>Vaulted End</td>
		<td><a href="https://modrinth.com/mod/vaulted-end">Project page</a></td>
		<td>Polymer</td>
	</tr>
	<tr>
		<td colspan="4">Server-side End ship tweak. This replaces Elytra item frames with vaults and trial spawners, and Polymer keeps it usable with vanilla clients. I could not find a standalone wiki, so the project page is the reference link here.</td>
	</tr>
</table>
