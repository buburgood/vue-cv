<template>
  <div class="cv-container">
    <div class="cv-inner">
      <!-- LEFT SIDE: PHOTO + ID + NAME -->
      <div class="cv-left">
        <div class="photo-wrapper">
          <img :src="profilePhoto" alt="Student Profile Photo" class="profile-photo" />
        </div>
        <h1 class="cv-name">{{ fullName }}</h1>
        <div class="student-id-badge">
          <i class="fas fa-id-card"></i> {{ studentId }}
        </div>
        <div class="contact-info">
          <p><i class="fas fa-envelope"></i> {{ email }}</p>
          <p><i class="fas fa-phone-alt"></i> {{ phone }}</p>
          <p><i class="fas fa-map-marker-alt"></i> {{ location }}</p>
        </div>
      </div>

      <!-- RIGHT SIDE: EDUCATIONAL HISTORY -->
      <div class="cv-right">
        <div class="section-title">
          <i class="fas fa-graduation-cap"></i>
          <span>Educational History</span>
        </div>
        <div class="education-list">
          <div v-for="(edu, index) in educationHistory" :key="index" class="edu-card">
            <div class="edu-degree">
              <i class="fas fa-award"></i> {{ edu.degree }}
            </div>
            <div class="edu-institution">
              <i class="fas fa-university"></i> {{ edu.institution }}
            </div>
            <div class="edu-period">
              <i class="far fa-calendar-alt"></i> {{ edu.period }}
            </div>
            <div v-if="edu.description" class="edu-description">
              <i class="fas fa-pen-fancy"></i> {{ edu.description }}
            </div>
          </div>
        </div>
        <div class="extra-badge">
          <i class="fas fa-certificate"></i> Actively seeking  opportunities in Project Management, Business Analysis, and UI/UX Design
        </div>
      </div>
    </div>
    <footer>
      <i class="far fa-file-alt"></i> Curriculum Vitae · Last updated {{ currentDate }}
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      studentId: "23515040",
      fullName: "Abdul Fattah Majdy Muhammad",
      profilePhoto: "/profile.jpeg",
      email: "abdulfattahmm@student.ub.ac.id",
      phone: "+62 812 3456 7890",
      location: "Jakarta, Special Capital Region of Jakarta / Malang, East Java / Remote",
      educationHistory: [
        {
          degree: "Bachelor of Management Information Systems (ongoing)",
          institution: "Brawijaya University, Malang, Indonesia",
          period: "2023 – 2027",
          description: "Current GPA: 3.6/4.0. Coursework: Advanced Web Programming, Mobile Application Development, UI/UX Design, Business Process Modelling, Enterprise Architecture, and Geoinformatics."
        },
        {
          degree: "Senior High School Diploma (Natural Sciences Major)",
          institution: "National Senior High School 4, Central Jakarta, Special Capital Region of Jakarta",
          period: "2020 – 2023",
          description: "Specialization in Natural Sciences, focusing on advanced mathematics, biology, chemistry, and physics."
        }
      ]
    };
  },
  computed: {
    currentDate() {
      const now = new Date();
      return now.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
    }
  }
};
</script>

<style scoped>
/* Copy all the CSS from the original <style> block here */
* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: linear-gradient(135deg, #f5f7fc 0%, #eef2f6 100%); font-family: 'Inter', sans-serif; padding: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center; }
.cv-container { width: 100%; height: 100vh; background: #ffffff; border-radius: 0; box-shadow: none; overflow: hidden; }
.cv-inner { display: flex; flex-wrap: wrap; height: 100%; }
.cv-left { flex: 1; min-width: 280px; background: #1e2a3e; color: #f0f3f8; padding: 2rem 1.8rem; display: flex; flex-direction: column; align-items: center; text-align: center; height: 100%; overflow-y: auto; }
.photo-wrapper { width: 170px; height: 170px; border-radius: 50%; background: #fff; padding: 4px; margin-bottom: 1.5rem; box-shadow: 0 12px 22px -8px rgba(0,0,0,0.3); }
.profile-photo { width: 100%; height: 100%; object-fit: cover; border-radius: 50%; border: 2px solid #ffffff; }
.cv-name { font-size: 1.8rem; font-weight: 700; margin: 0.5rem 0 0.25rem; color: white; }
.student-id-badge { background: rgba(255,255,255,0.18); padding: 0.4rem 1rem; border-radius: 40px; font-size: 0.9rem; margin: 0.75rem 0 0.5rem; }
.contact-info { margin-top: 1.5rem; width: 100%; border-top: 1px solid rgba(255,255,255,0.2); padding-top: 1.2rem; font-size: 0.85rem; }
.contact-info p { margin: 0.5rem 0; display: flex; justify-content: center; gap: 8px; }
.contact-info i { width: 24px; color: #9ab3d5; }
.cv-right { flex: 2; background: white; padding: 2rem; height: 100%; overflow-y: auto; }
.section-title { font-size: 1.6rem; font-weight: 700; color: #1e2a3e; border-left: 5px solid #3b82f6; padding-left: 1rem; margin-bottom: 1.5rem; display: flex; align-items: center; gap: 0.75rem; }
.section-title i { color: #3b82f6; }
.education-list { display: flex; flex-direction: column; gap: 1.6rem; }
.edu-card { background: #f9fafc; border-radius: 1.2rem; padding: 1.2rem 1.4rem; border: 1px solid #e9edf2; }
.edu-degree { font-size: 1.25rem; font-weight: 700; color: #0f2b3d; display: flex; align-items: center; gap: 0.6rem; margin-bottom: 0.5rem; }
.edu-institution { font-weight: 500; color: #2c3e66; margin-left: 1.8rem; margin-bottom: 0.3rem; display: flex; align-items: center; gap: 8px; }
.edu-period { margin-left: 1.8rem; font-size: 0.85rem; color: #5b6e8c; background: #eef3fc; display: inline-block; padding: 0.2rem 0.8rem; border-radius: 20px; }
.edu-description { margin-top: 0.6rem; font-size: 0.9rem; color: #3a4a6e; margin-left: 1.8rem; border-left: 2px solid #dce5ef; padding-left: 0.8rem; }
.extra-badge { margin-top: 2rem; background: #eef2ff; border-radius: 1rem; padding: 0.8rem 1.2rem; font-size: 0.8rem; color: #1f3a6b; display: flex; align-items: center; gap: 10px; justify-content: center; }
footer { background: #f8fafd; text-align: center; padding: 0.9rem; font-size: 0.75rem; color: #5c6f87; border-top: 1px solid #e2e8f0; }
@media (max-width: 760px) { body { padding: 1rem; } .cv-left { padding: 1.5rem; } .cv-right { padding: 1.5rem; } .photo-wrapper { width: 130px; height: 130px; } }
</style>
