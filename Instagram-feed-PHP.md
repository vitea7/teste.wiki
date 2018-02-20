  <?php

    $token = 'XXXX';
    $user_id = 'YYYY';

    $url = 'https://api.instagram.com/v1/users/'.$user_id.'/media/recent/?access_token='.$token;

    $data = file_get_contents($url);

    $json = json_decode($data);

        for($i=0; $i<5; $i++) {
             $first_photo = $json->data[$i];
            // Change "standard_resolution" to "thumbnail" or "low_resolution"
            $image = $first_photo->images->standard_resolution;
            $image_url = $image->url;
            ?>
            <a target="_blank" href="<?php echo $json->data[$i]->link; ?>" >
                 <img src="<?php echo $image_url?>" rel="nofollow" alt="insta-photos">
            </a>
        <? } ?>