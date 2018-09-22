### BufferReader Example...

    BufferedReader inputReader = null;
    try {
        inputReader = new BufferedReader(new FileReader("testFile.txt"));

        // code to process the input file

        // Declare a String variable to hold the current line
        String line = null;

        while (inputReader.ready()) {
            // read each line in here
            line = inputReader.readLine();

            // now process the line in some way
            // this will usually be in another method that
            // we pass the line to.
        }

    } catch (FileNotFoundException fileNotFound) {
        fileNotFound.printStackTrace();
    } catch (IOException ioException) {
        ioException.printStackTrace();
    } catch (Exception exception) {
        exception.printStackTrace();
    } finally {
        try {
            if (inputReader != null) {
                inputReader.close();
            }
        } catch (Exception exception) {
            exception.printStackTrace();
        }