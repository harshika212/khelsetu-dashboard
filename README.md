# khelsetu-dashboard
import { useState } from "react";
import { Dashboard } from "./components/Dashboard";
import { AthleteProfile } from "./components/AthleteProfile";
import { AddAthleteForm } from "./components/AddAthleteForm";
import { PerformanceView } from "./components/PerformanceView";
import { Toaster } from "./components/ui/sonner";

type View = 'dashboard' | 'profile' | 'add-athlete' | 'performance';

export default function App() {
  const [currentView, setCurrentView] = useState<View>('dashboard');
  const [selectedAthlete, setSelectedAthlete] = useState(null);

  const handleAthleteClick = (athlete: any) => {
    setSelectedAthlete(athlete);
    setCurrentView('performance');
  };

  const handleAthleteProfileClick = (athlete: any) => {
    setSelectedAthlete(athlete);
    setCurrentView('profile');
  };

  const handleAddAthlete = () => {
    setCurrentView('add-athlete');
  };

  const handleBack = () => {
    setCurrentView('dashboard');
    setSelectedAthlete(null);
  };

  const handleAthleteAdded = (newAthlete: any) => {
    // In a real app, this would update the athletes data in a global state or refetch from API
    console.log("New athlete added:", newAthlete);
    setCurrentView('dashboard');
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 to-blue-50">
      {currentView === 'dashboard' && (
        <Dashboard 
          onAthleteClick={handleAthleteClick}
          onAthleteProfileClick={handleAthleteProfileClick}
          onAddAthlete={handleAddAthlete}
        />
      )}
      
      {currentView === 'profile' && selectedAthlete && (
        <AthleteProfile 
          athlete={selectedAthlete}
          onBack={handleBack}
        />
      )}

      {currentView === 'performance' && selectedAthlete && (
        <PerformanceView 
          athlete={selectedAthlete}
          onBack={handleBack}
        />
      )}
      
      {currentView === 'add-athlete' && (
        <AddAthleteForm 
          onBack={handleBack}
          onAthleteAdded={handleAthleteAdded}
        />
      )}
      
      <Toaster />
    </div>
  );
}
