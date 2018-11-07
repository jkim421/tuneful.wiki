# Database Schema

## `users`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

## `artists`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, foreign_key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>bio</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>location</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>profile_picture</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
 <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

## `songs`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>artist_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>album_id</td>
    <td>integer</td> 
    <td>not null, foreign key</td>
  </tr>
  <tr>
    <td>url</td>
    <td>string</td> 
    <td>not null, unique</td>
  </tr>
  <tr>
    <td>downloadable?</td>
    <td>boolean</td> 
    <td>not null</td>
  </tr>
 <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
 </table>

## `albums`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>artist_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>release_date</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>genre</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>album_picture</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>downloadable?</td>
    <td>boolean</td> 
    <td>not null</td>
  </tr>
 <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

## `user_comments`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>album_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>body</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
   </tr>
   <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
   </tr>
</table>

## `user_follows`
<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>artist_id</td>
    <td>string</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
   </tr>
   <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
   </tr>
</table>