This image size should be sufficient for most users, and if there is an image associated with the currently selected date, then the unavailable image will be replaced with the stored image in the code behind logic. Once all of this is complete, you should be left with a user interface like the one shown in Figure 7-2.

![](bbox=[0.14, 0.19, 0.93, 0.57])

# FIGURE 7-2

# Database

For the database solution, you will need to create all of the required tables outlined in the design. Figure 7-3 shows the complete database schema for the measurement log page.

In addition to creating the tables and relationships, you also need to add a unique index to the measurement_images table. This will ensure that for any given entry date, users will have only one associated image. You should add a new index called UIX_measurement_images and select both the file_name and user_id columns. The combination of both should take care of the unique image requirement because the entry date is embedded in the file_name column as part of the custom naming convention that was designed.