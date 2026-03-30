rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /inmuebles/{id} {
      allow read, write: if true;
    }
  }
}
