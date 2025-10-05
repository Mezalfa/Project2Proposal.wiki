Welcome to the Project2Proposal wiki!


#[View Project2 pdf proposal here](https://github.com/Mezalfa/Project2Proposal/blob/013a38e1389623a47d87fa302596d87b658424f5/Project2proposal.pdf)

# Project Description

Our web application allows users to upload or connect their SocialNetwork X account (Pinterest or Google Photos) to analyze images of people’s outfits. The system uses Google Cloud Vision API to detect clothing items, colors, textures, and patterns. The extracted visual data is then passed to Google Gemini API, which classifies the style, era, and fashion influences of each outfit and provides recommendations for purchasing similar clothing items online. The main purpose of the application is to help users identify, understand, and shop for fashion styles seen in their own photos or social media feeds. Users can explore their wardrobe or trending outfits, learn about the era and style, and discover options to purchase similar items. All processed results are stored in a Google-hosted database (Firestore or Datastore), allowing users to maintain a history of analyzed outfits, retrieve past analyses, and track fashion trends over time.

## Mockup

 ### On this page, users can upload an image by clicking the select image button, insert an image URL or connect to Google/Pinterest user account.

![Mockup 1](https://github.com/Mezalfa/Project2Proposal/blob/423d536abe214d0045fd80ce73e422b8659f81cc/mockup1.jpg)



  ### After uploading, the selected image will be displayed as shown below. Users can then click the Analyze button to begin processing.


![Mockup 2](https://github.com/Mezalfa/Project2Proposal/blob/7fa4ff4365b2a0a75de4066a702503791772bb3e/mockup2.jpg)

  ### While the system is analyzing the image, the page will look like this:


![Mockup 3](https://github.com/Mezalfa/Project2Proposal/blob/7fa4ff4365b2a0a75de4066a702503791772bb3e/mockup3.jpg)


 ### Finally, the analysis results will be displayed in the following format, including:era, style tags, top-3 candidates, shopping tips...

![Mockup 4](https://github.com/Mezalfa/Project2Proposal/blob/7fa4ff4365b2a0a75de4066a702503791772bb3e/mockup4.jpg)

## System Diagram

![Sys](https://github.com/Mezalfa/Project2Proposal/blob/7fa4ff4365b2a0a75de4066a702503791772bb3e/systemdiagram.jpeg)

## Flow of Control Details (steps in processing with technical details - what you are doing/using)

`Flow Control Structure`

1.Start:
  *  Check user access to the application.

2. Upload Image:
  * Options:
      *  Select Image Button
      * Insert Image URL
      *  Connect to Google/Pinterest Account
   * After the user's choice, the following actions can occur:
       * Image Uploaded: Display uploaded image.
       * Invalid Input: Return to step 2 for the user to try again.

3. Display Uploaded Image:
       * Action: Show the selected image on the page.

4. Click Analyze Button:
   * Decision Point:
       * If the user clicks "Analyze": Proceed to process the image.
       * If not clicked: Remain on the current screen.

5. Process Photo:
       * Action: Use Google Vision API and Google Gemini to analyze the uploaded photo.

6. Display Analysis Results:

      * Results Format:
         * Era
         * Style Tags
         * Top-3 Candidates
         * Shopping Tips

7. Store Analysis Data:
       *  Action: Store analysis results along with the photo URL hash in Google Datastore or Firestore.

8. End:
      * Return to step 2 for further analysis or close the application.