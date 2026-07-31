export default function Portfolio() {
  return (
    <div className="min-h-screen bg-slate-50 text-slate-800">
      <section className="bg-blue-900 text-white p-12 text-center">
        <h1 className="text-5xl font-bold">Stalin S</h1>
        <p className="text-xl mt-3">Senior Acoustic Consultant</p>
        <p className="mt-2">Building Acoustics • Environmental Noise • Vibration Control</p>
      </section>

      <div className="max-w-5xl mx-auto p-8 grid gap-6">
        <div className="bg-white rounded-3xl shadow p-6">
          <h2 className="text-2xl font-semibold mb-3">About Me</h2>
          <p>
            Experienced Senior Acoustic Consultant with expertise in architectural acoustics,
            environmental noise assessment, building acoustics, room acoustics and noise & vibration control.
          </p>
        </div>

        <div className="bg-white rounded-3xl shadow p-6">
          <h2 className="text-2xl font-semibold mb-3">Core Expertise</h2>
          <ul className="grid md:grid-cols-2 gap-2 list-disc pl-5">
            <li>Building Acoustics</li>
            <li>Architectural Acoustics</li>
            <li>Environmental Noise Assessment</li>
            <li>Noise & Vibration Control</li>
            <li>Acoustic Modelling</li>
            <li>HVAC Noise Control</li>
          </ul>
        </div>

        <div className="bg-white rounded-3xl shadow p-6">
          <h2 className="text-2xl font-semibold mb-3">Projects</h2>
          <p>Commercial Offices, Residential Developments, Hospitals, Hotels, Educational Facilities and Industrial Projects.</p>
        </div>

        <div className="bg-white rounded-3xl shadow p-6">
          <h2 className="text-2xl font-semibold mb-3">Software</h2>
          <p>SoundPLAN • CadnaA • INSUL • Odeon • AutoCAD</p>
        </div>

        <div className="bg-white rounded-3xl shadow p-6 text-center">
          <h2 className="text-2xl font-semibold mb-3">Contact</h2>
          <p>Email: your-email@example.com</p>
          <p>Location: Hyderabad, India</p>
          <p className="mt-3 text-blue-700">LinkedIn URL Here</p>
        </div>
      </div>
    </div>
  );
}
