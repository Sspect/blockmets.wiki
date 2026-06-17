As the server runs, the world naturally grows larger over time. This is not a problem while the server is running, but it makes sharing world downloads more cumbersome.

Just in case players want a world download i do the folowing before a new season (server reset) I open the world in MCA Selector and use Tools → Filter Chunks. I select Delete and keep the default filter of Inhabited Time < 5 minutes.

<img width="397" height="392" alt="Screenshot 2026-06-17 132724" src="https://github.com/user-attachments/assets/9f69d58c-346f-4e0e-a737-ad329de67b48" />

This removes chunks that were only briefly visited, reducing the file size without affecting important builds and explored areas.

Afterward, I upload two versions of the world to Google Drive:


[text](url)

<table>
  <tr>
    <th>Download</th>
    <th>Preview</th>
    <th>Description</th>
  </tr>

  <tr>
    <td>
      <a href="https://drive.google.com/drive/folders/1vUkRuZwrBWL5s70ldE0F0ApXC95i6L6u" target="_blank">
        full-blockmets-2025-2026
      </a>
    </td>
    <td>
      <img width="50%" alt="Full world preview" src="https://github.com/user-attachments/assets/ec2e0dda-4bd9-4959-bc59-4a993f53be42" />
    </td>
    <td>
      The complete world backup. Every generated chunk is included, even those that were only visited for a short time.
    </td>
  </tr>

  <tr>
    <td>
      <a href="https://drive.google.com/drive/folders/1-Gth7FXykHhNkD1HXJA2sVtciu4EIxWe" target="_blank">
        small-blockmets-2025-2026
      </a>
    </td>
    <td>
      <img width="50%" alt="Small world preview" src="https://github.com/user-attachments/assets/a583d11c-957b-4670-8a54-64612bfd80b1" />
    </td>
    <td>
      An optimized version of the world. Chunks with an inhabited time of less than five minutes have been removed to reduce the download size. If anything appears to be missing, players should download the full version instead.
    </td>
  </tr>
</table>