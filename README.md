import Navbar from "@/components/Navbar";
import UploadZone from "@/components/UploadZone";
import RecentHistory from "@/components/RecentHistory";
import Recommendations from "@/components/Recommendations";
import Footer from "@/components/Footer";
import { Zap, Shield, Search, Film, Star, Play, Clapperboard } from "lucide-react";
import cinemaBg from "@/assets/cinema-bg.jpg";
import { useAuth } from "@/contexts/AuthContext";
const Index = () => {
  const { user, loading } = useAuth();
  
  const scrollToInfo = () => {
    document.getElementById('features')?.scrollIntoView({
      behavior: 'smooth'
    });
  };
  return <div className="min-h-screen bg-background">
      <Navbar />
      
      {/* Hero Section */}
      <section className="relative pt-32 pb-24 overflow-hidden min-h-screen flex items-center">
        {/* Cinematic Movie Background */}
        <div className="absolute inset-0 bg-[#0B0C0D]" style={{
          backgroundImage: `url(${cinemaBg})`,
          backgroundSize: 'cover',
          backgroundPosition: 'center',
          backgroundRepeat: 'no-repeat'
        }} />
        
        {/* Animated floating cinema elements */}
        <div className="absolute inset-0 overflow-hidden pointer-events-none">
          <div className="absolute top-20 left-10 opacity-10 animate-float">
            <Film className="h-16 w-16 text-primary" />
          </div>
          <div className="absolute top-40 right-20 opacity-10 animate-float" style={{ animationDelay: '1s' }}>
            <Star className="h-12 w-12 text-primary" />
          </div>
          <div className="absolute bottom-40 left-20 opacity-10 animate-float" style={{ animationDelay: '2s' }}>
            <Play className="h-14 w-14 text-primary" />
          </div>
          <div className="absolute bottom-20 right-10 opacity-10 animate-float" style={{ animationDelay: '1.5s' }}>
            <Clapperboard className="h-16 w-16 text-primary" />
          </div>
          <div className="absolute top-1/3 left-1/4 opacity-5 animate-spin-slow">
            <Film className="h-32 w-32 text-primary" />
          </div>
        </div>
        
        {/* Animated gradient orbs for depth */}
        <div className="absolute inset-0">
          <div className="absolute top-20 left-10 w-96 h-96 bg-primary/20 rounded-full blur-[120px] animate-float" />
          <div className="absolute bottom-20 right-10 w-80 h-80 bg-primary/15 rounded-full blur-[100px] animate-float" style={{
            animationDelay: '2s'
          }} />
          <div className="absolute top-1/2 left-1/3 w-64 h-64 bg-primary/10 rounded-full blur-[80px] animate-float" style={{
            animationDelay: '4s'
          }} />
        </div>

        {/* Dark gradient overlay for legibility */}
        <div className="absolute inset-0 bg-gradient-hero" />
        <div className="absolute inset-0 bg-[#0B0C0D]/40" />
        
        <div className="container mx-auto px-6 lg:px-12 relative z-10 max-w-[1200px]">
          <div className="text-center space-y-8">
            {/* Pill Tag */}
            <div className="animate-slide-up">
              <span className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/20 border border-primary/30 text-primary text-sm font-medium">
                <Zap className="h-4 w-4" />
                Ultra-fast AI Powered movie finder
              </span>
            </div>

            {/* Main Heading */}
            <h1 className="font-heading text-[clamp(2.5rem,6vw,5rem)] font-bold uppercase tracking-[0.08em] leading-[1.1] text-[#F5F5F5] animate-slide-up" style={{
              animationDelay: '0.1s'
            }}>
              Find Any Movie
              <br />
              <span className="text-primary">In Seconds</span>
            </h1>
            
            {/* Sub-header */}
            <p className="text-[clamp(1rem,2vw,1.25rem)] font-sans tracking-[0.02em] leading-[1.6] text-[#C9C9C9] max-w-3xl mx-auto animate-slide-up" style={{
              animationDelay: '0.2s'
            }}>
              Upload a clip, paste a link, or drop a screenshot — ClipFind instantly tells you the movie
            </p>

            {/* Upload Zone */}
            <div className="animate-slide-up max-w-3xl mx-auto" style={{
              animationDelay: '0.3s'
            }}>
              <UploadZone />
            </div>

            {/* CTA Button */}
            <div className="flex items-center justify-center animate-slide-up" style={{
              animationDelay: '0.4s'
            }}>
              <button 
                onClick={scrollToInfo} 
                className="text-base text-[#EAEAEA] hover:text-primary transition-colors underline underline-offset-4"
              >
                How it works
              </button>
            </div>
          </div>
        </div>
      </section>

      {/* Recent History Section - Only for logged in users */}
      {!loading && user && <RecentHistory />}

      {/* Recommendations Section - Only for logged in users */}
      {!loading && user && <Recommendations />}

      {/* Features Section */}
      <section id="features" className="py-16 lg:py-24 border-t border-border/30 bg-gradient-to-b from-background to-muted/10">
        <div className="container mx-auto px-6 lg:px-12 max-w-[1200px]">
          <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-8 lg:gap-12">
            <div className="group text-center space-y-5 p-8 lg:p-10 rounded-2xl bg-card/30 backdrop-blur-sm border border-border/40 hover:border-primary/40 transition-all duration-300 hover:shadow-glow hover:-translate-y-2">
              <div className="inline-flex p-5 rounded-2xl bg-gradient-card shadow-lg group-hover:scale-110 transition-transform duration-300">
                <Zap className="h-7 w-7 text-primary" />
              </div>
              <h3 className="font-heading text-xl uppercase tracking-wide">Lightning Fast</h3>
              <p className="text-muted-foreground text-sm leading-relaxed">
                Get results in under 8 seconds with our advanced AI recognition
              </p>
            </div>

            <div className="group text-center space-y-5 p-8 lg:p-10 rounded-2xl bg-card/30 backdrop-blur-sm border border-border/40 hover:border-primary/40 transition-all duration-300 hover:shadow-glow hover:-translate-y-2">
              <div className="inline-flex p-5 rounded-2xl bg-gradient-card shadow-lg group-hover:scale-110 transition-transform duration-300">
                <Search className="h-7 w-7 text-primary" />
              </div>
              <h3 className="font-heading text-xl uppercase tracking-wide">Highly Accurate</h3>
              <p className="text-muted-foreground text-sm leading-relaxed">
                95%+ accuracy rate across millions of movies and scenes
              </p>
            </div>

            <div className="group text-center space-y-5 p-8 lg:p-10 rounded-2xl bg-card/30 backdrop-blur-sm border border-border/40 hover:border-primary/40 transition-all duration-300 hover:shadow-glow hover:-translate-y-2 sm:col-span-2 lg:col-span-1">
              <div className="inline-flex p-5 rounded-2xl bg-gradient-card shadow-lg group-hover:scale-110 transition-transform duration-300">
                <Shield className="h-7 w-7 text-primary" />
              </div>
              <h3 className="font-heading text-xl uppercase tracking-wide">Secure & Private</h3>
              <p className="text-muted-foreground text-sm leading-relaxed">
                Your uploads are encrypted and automatically deleted after analysis
              </p>
            </div>
          </div>
        </div>
      </section>

      <Footer />

      <style>{`
        @keyframes scroll {
          0% { transform: translateX(0); }
          100% { transform: translateX(-200px); }
        }
        .scrollbar-hide::-webkit-scrollbar {
          display: none;
        }
        .scrollbar-hide {
          -ms-overflow-style: none;
          scrollbar-width: none;
        }
      `}</style>
    </div>;
};
export default Index;
