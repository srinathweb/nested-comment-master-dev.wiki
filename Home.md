Welcome to the nested-comment-master-dev wiki!

This is Simple php Class  for creating nested comments.you can create nested comments easily.

## add new parent comment
`<!-- include nasted comment class -->`
`<?php include('kw_nestedcomment.php');
$mycomment=new nestedcomment(); 
  $user=$_POST['user'];
  $comment=$_POST['comment'];
  $mycomment->addcomment($user,$comment); //user name and your comment

 ?>`
`<!-- end included class -->`


## show all comments

<?php include('kw_nestedcomment.php');
$mycomment=new nestedcomment(); 
$mycomment->displaycomments(); //give json formated  data
//for use it
`$Array = json_decode($mycomment->displaycomments(), true);  //decode json formated data`

`foreach ($Array as $key => $value)`
`{`
      
        `$subcomment=$value['is_reply'];`
       `//check wether comment is subcomment`
       `if($subcomment!=1){`
                 `echo '<div class="commententry">';`
                   `echo '<h2>Comment:'.$value['commented_user'].'<span id="left">'.$value['datecreated'].'</span></h2>';`
                   `echo '<p>'.$value['comment'].'<br><br><br><a class="reply" >reply</a></p>';`
                            `echo '<div class="replybox" style="display:none;">';`
						    `echo '<p>Name:</P><p><input type="text" name="ruser" id="ruser"></p>';`
						    `echo '<input type="hidden" id="commentid" value="'.$value['id'].'">';`
							`echo '<p>Comment</P><p><textarea name="rcomment" id="rcomment" cols="70" rows="5"></textarea></p>';`
							`echo '<p><input type="submit" value="Reply" class="replyc"></p>';`
						    `echo '</div>';`
	              `echo '</div>';`

	                        

            	 
			`}`
		`else{`
            `echo '<div class="reply">';`
	         `echo '<p>'.$value['comment'].'<br>@'.$value['commented_user'].'</p>';`
		    `echo '</div>';`


		`}`
		    
   
`}`

`?>`
`<!-- end display comments -->`


 

