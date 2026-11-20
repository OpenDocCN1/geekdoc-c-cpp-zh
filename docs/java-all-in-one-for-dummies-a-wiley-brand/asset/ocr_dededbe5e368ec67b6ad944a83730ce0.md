The following paragraphs describe what its methods do:

+   -> 8 The doGet method calls the getMovieList method to get a string that contains a list of all the movies, separated by break (<br>) tags. Then it uses a series of out.println statements to write HTML that displays this list.

+   -> 28 The doPost method simply calls the doGet method. That way, the servlet works whether it is invoked by a GET or a POST request.

+   -> 35 The getMovieList method calls the MovieIO.getMovies method to get an ArrayList that contains all the movies read from the file. Then it uses an enhanced for loop to retrieve each Movie object. Each movie’s year and title is added to the msg string, separated by <br> tags.