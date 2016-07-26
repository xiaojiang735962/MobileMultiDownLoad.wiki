Welcome to the MobileMultiDownLoad wiki!
###MobileMultiDownLoad
* This is a using HttpURLConnection Get request achieve MobileMultiDownLoad
* May be it can help you
###Code:

        URL url = new URL(path);
	    HttpURLConnection conn = (HttpURLConnection) url.openConnection();
	    conn.setRequestMethod("GET");
	    conn.setConnectTimeout(5000);
        conn.setReadTimeout(5000);