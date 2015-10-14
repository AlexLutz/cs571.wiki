'''
public double getF1(NERNode[] gold, NERNode[] sys)
{
    int correct = 0, prediction = 0, total = 0;

    for(int i = 0; i < gold.length; i++){
       String s = sys[i].getNamedEntityTag();
       String g = gold[i].getNamedEntityTag(); 

        if(g != null)
           total++;
        if(s != null) {
            prediction++;
            if(s.isNamedEntityTag(g))
                correct++;
        }
    }

    double precision = correct / total;
    double recall = correct / prediction;
    return 2d * precision * recall / (precision + recall);
}
'''