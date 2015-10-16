    public void getF1(NERNode[] gold, NERNode[] sys)
    {  
         double f1;  
         int precision, recall;  
         int true = 0;  
         int gold_len=0, sys_len=0;  
         for (int i = 0; i<gold.length; i++) {  
         if(gold[i]!=null) gold_len++;  
         if(sys[i]!=null) sys_len++;  

         if(gold[i]!=null && gold[i].isNamedEntityTag(sys[j].getNamedEntityTag())) {
             true++;
          }
      }

      precision = true/gold_len;
      recall = true/sys_len;
      f1 = 2.0*precision*recall/(precision + recall);
      return; // TODO:
    }