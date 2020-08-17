```
REGISTER SECSY DEVELOPER CODE ID



<table>
  <tr>
   <td>```

<strong><code>PATH</code></strong>
   </td>
   <td><code>https://api.secsy.cloud/api/secsy_developer/[<strong>DEVELOPER_UID</strong>]/code_id</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>METHOD</code></strong>
   </td>
   <td><code>POST</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>HEADER</code></strong>
   </td>
   <td><strong><code>API_KEY_MASTER</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>BODY</code></strong>
   </td>
   <td><code>{</code>
<p>
<code>  "linked_uid": "[<strong>MAC_ADDRESS</strong>]"</code>
<code>}</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>RESPONSE</code></strong>
   </td>
   <td><code>{</code>
<p>
<code>  "new_device_id": "[<strong>NEW_DEVICE_ID</strong>]",</code>
<code>  "encryption_key":"[<strong>NEW_ENCRYPTION_KEY</strong>]"</code>
<code>  "api_key_client": "[<strong>NEW_API_KEY_CLIENT</strong>]"</code>
<code>}</code>
   </td>
  </tr>
</table>



```
REGISTER SECSY ACCESS CONTROL DEVICE



<table>
  <tr>
   <td>```

<strong><code>PATH</code></strong>
   </td>
   <td><code>https://api.secsy.cloud/api/access_control_device?developer_id=[<strong>DEVELOPER_ID</strong>]</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>METHOD</code></strong>
   </td>
   <td><code>POST</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>HEADER</code></strong>
   </td>
   <td><strong><code>API_KEY_CLIENT</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>BODY</code></strong>
   </td>
   <td><code>{</code>
<p>
<code>  "mac_address": "[<strong>MAC_ADDRESS</strong>]",</code>
<code>  "code_id": "[<strong>NEW_DEVICE_ID</strong>]",</code>
<code>  "name": "[<strong>DEVICE_NAME</strong>]",</code>
<code>  "relays": [</code>
<p>
<code>    {</code>
<p>
<code>      "name": "[<strong>RELAY_1_NAME</strong>]"</code>
<code>    },</code>
<p>
<code>    {</code>
<p>
<code>      "name": "[<strong>RELAY_2_NAME</strong>]"</code>
<code>    }</code>
<p>
<code>  ]</code>
<p>
<code>}</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>RESPONSE</code></strong>
   </td>
   <td>
   </td>
  </tr>
</table>



```
GET MQTT CREDENTIALS



<table>
  <tr>
   <td>```

<strong><code>PATH</code></strong>
   </td>
   <td><code>https://api.secsy.cloud/api/mqtt_credential?code_id=[<strong>NEW_DEVICE_ID</strong>]</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>METHOD</code></strong>
   </td>
   <td><code>POST</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>HEADER</code></strong>
   </td>
   <td><strong><code>API_KEY_CLIENT</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>BODY</code></strong>
   </td>
   <td><code>[<strong>NEW_DEVICE_ID</strong>]</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>RESPONSE</code></strong>
   </td>
   <td><code>{</code>
<p>
<code>  "client_uid": "[<strong>CLIENT_UID</strong>]",</code>
<code>  "username": "[<strong>USERNAME</strong>]",</code>
<code>  "password": "[<strong>PASSWORD</strong>]"</code>
<code>}</code>
   </td>
  </tr>
</table>



```
CODES



<table>
  <tr>
   <td>```

<strong><code>DEVELOPER_ID</code></strong>
   </td>
   <td><code>6pFHMc</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>API_KEY_MASTER</code></strong>
   </td>
   <td><code>0bfdfeb425f5fb182c61965bff2fce079e9b20b8</code>
   </td>
  </tr>
  <tr>
   <td><strong><code>DEVELOPER_UID</code></strong>
   </td>
   <td><code>42a5f0fb-56c2-4614-ad70-41399bcda513</code>
   </td>
  </tr>
</table>



```
ESEMPI DELLE CHIAMATE

REGISTER SECSY DEVELOPER CODE ID



```
POST /api/secsy_developer/42a5f0fb-56c2-4614-ad70-41399bcda513/code_id HTTP/1.1
Host: api.secsy.cloud
ApiKey: 0bfdfeb425f5fb182c61965bff2fce079e9b20b8
Content-Type: application/json

{
  "linked_uid": "98723EA5A650"
}

```



```
REGISTER SECSY ACCESS CONTROL DEVICE



```
POST /api/access_control_device?developer_id=6pFHMc HTTP/1.1
Host: api.secsy.cloud
ApiKey: sMvx1erXsj4MD1SrMKmFPqH0RG5cDg8Rp3dFX1HK
Content-Type: application/json

{
  "mac_address": "98723EA5A650",
  "code_id": "ywccNemsMyLZ3hJ7tIfb",
  "name": "SECSY-98723EA5A650",
  "relays": [
    {
      "name": "RELAY 1"
    },
    {
      "name": "RELAY 2"
    }
  ]
}

```



```
GET MQTT CREDENTIALS



```
POST /api/mqtt_credential?code_id=ywccNemsMyLZ3hJ7tIfb HTTP/1.1
Host: api.secsy.cloud
ApiKey: sMvx1erXsj4MD1SrMKmFPqH0RG5cDg8Rp3dFX1HK
```

