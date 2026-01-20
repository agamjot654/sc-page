
import React from 'react';

const Footer: React.FC = () => {
  const currentYear = new Date().getFullYear();

  return (
    <footer className="w-full py-10 border-t border-white/5 flex flex-col items-center gap-4 mt-auto">
      <div className="flex flex-col items-center gap-2">
        <p className="text-white/30 text-[9px] sm:text-[10px] uppercase tracking-[0.3em] font-medium text-center px-4">
          Based in India • Available for collaboration
        </p>
        <div className="flex items-center gap-1.5 text-white/20 text-xs mt-1">
          <span className="size-1 bg-green-500 rounded-full animate-pulse"></span>
          <span>Open to new opportunities</span>
        </div>
      </div>
      
      <div className="flex items-center gap-1 text-white/20 text-[11px] sm:text-xs font-light">
        <span>© {currentYear} Agam Baidwan. All rights reserved.</span>
      </div>
    </footer>
  );
};

export default Footer;
