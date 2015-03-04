If you are using Flask-S3 to host static assets on Amazon S3 you must add a CORS configuration that allows assets to be loaded on your server. 

Use the following configuration unless you know better:

    <CORSConfiguration>
        <CORSRule>
            <AllowedOrigin>*</AllowedOrigin>
            <AllowedMethod>GET</AllowedMethod>
            <MaxAgeSeconds>3000</MaxAgeSeconds>
            <AllowedHeader>Authorization</AllowedHeader>
        </CORSRule>
    </CORSConfiguration>
