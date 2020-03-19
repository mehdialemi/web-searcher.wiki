1. Get a url from fetch list and download it

2. (A) For update urls, calculate signature from content
      (A.1) If duplicate is detected, publish duplicate to Kafka (or NoSQL)
      (A.2) If updated content is observed, send content to Kafka (or NoSQL)
   (B) For new urls, send content to Kafka (or NoSQL)
   (D) For deleted contents, send delete info to Kafka

3. Extract data from content and send structured document to Kafka (or NoSQL)
   (A) Meta-data: content-type, language
   (C) Anchors: web pages, images, videos, ...
   (D) Main fields: title, keywords, H1, H2, H3, bullets,tables, paragraphs

4. Identify document difference with its previous version
   (A) Field update
   (B) Field delete
   (C) Field add

5. Update statistics about document change
   (A) How many times a field is updated
   (B) Calculate update percentage
   (C) Categorize document based on update to
        (C.1) All_Fields_Frequent: All fields are updated frequently
        (C.2) All_Fields_Random: All fields could be updated
        (C.3) Some_Fields_Random: Some fields may be updated
        (C.4) Some_Fields: Some specific fields may be updated
        (C.5) One_Field: Just one specific fields may be updated
        (C.6) All_Fields_Rare: Rare update is expected

6. Base on document change information, update index