Welcome to the method-to-run-a-song-from-a-songlist wiki!

****This is a quick method to play a song from a given songlist****


public void run() {
            String message = null; //start at null
            try {
                while ((message = reader.readLine()) != null) { //read the line user inputs
                    if (message.equals("requestSongs")) { //if user says "requestSongs"
                        System.out.println("Sending..."); 
                        System.out.println("listSong.size() = " + listSong.size()); //print out the size of the songlist
                        for (String x : listSong) { 
                            System.out.println("Sent : " + x);
                            sendUser(x, userList); 
                        }
                        System.out.println("Stopped.");
                        sendUser("Stop", userList);
                    } else if (message.startsWith("Request ")) {
                        message = message.replaceFirst("Request ", "");

                        File file = new File(message);
                        InputStream fileStream = new FileInputStream(file); //input file
                        System.out.println("Requested : " + message);
                        long length = file.length();
                        if (length > Integer.MAX_VALUE) {
                            System.out.println("Too Large!");
                        }
                        byte[] bytes = new byte[(int) length];
                        int offset = 0; //what's left over of the song played
                        int numRead = 0; 
                        while (offset < bytes.length && (numRead = fileStream.read(bytes, offset, bytes.length - offset)) >= 0) {
                            offset += numRead;
                        }
                        if (offset < bytes.length) {
                            throw new IOException("Could not completely read file " + file.getName());
                        }
                        fileStream.close();
                        String value = new String(bytes);
                        sendUser("FileUpload", userList);
                        sendUser(value, userList);
                        sendUser("Done", userList);
                    }
                }
            } catch (Exception ffa) {
                ffa.printStackTrace(); //tells what happened and location
            }
        }