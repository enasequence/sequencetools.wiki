A utility application which uses the sequencetools library tro convert from EMBL flatfile format to XML is provided at [https://github.com/enasequence/ena-browser-flatfile-to-xml/](https://github.com/enasequence/ena-browser-flatfile-to-xml/)

       
        File file = new File(flatfile);
        File outputFile = new File(xmlfile);
        EmblEntryReader.Format format = EmblEntryReader.Format.EMBL_FORMAT;       

        try (BufferedWriter writer = new BufferedWriter(new FileWriter(outputFile));
             BufferedReader bufferedReader = new BufferedReader(new FileReader(file))) {
            writer.write("<?xml version=\"1.0\" encoding=\"UTF-8\"?>" + System.lineSeparator());
            writer.write("<ROOT>" + System.lineSeparator());

            EmblEntryReader inputReader = new EmblEntryReader(bufferedReader,
                    format, file.getName());
            inputReader.read();

            while (inputReader.isEntry()) {
                // Get the next EMBL Entry
                Entry entry = inputReader.getEntry();
                new XmlEntryWriter(entry).write(writer);
                writer.flush();
                inputReader.read();
            }
            writer.write("</ROOT>");
            System.out.println("Conversion complete.");
        }